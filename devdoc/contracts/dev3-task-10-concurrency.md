# DEV3 3.10 — 동시성·가시성 개발 상세 명세와 설계도

2026-10-22 · **작업 상세 설계 / D2 상세화 수용 / 기존 유한 모델 증거 보존 / 실제 DEV3 거래·thread 통합 미완료**

[공통 규칙](dev3-task-designs.md) · [개발 분해](../plans/dev3-implementation-plan.md#work-organization) · [동시성 정본](disk-storage-design.md#concurrency) · [변경 순서](disk-storage-design.md#mutation-protocol) · [snapshot 획득](disk-storage-design.md#snapshot-acquisition) · [관측 행 버전](disk-storage-design.md#observed-row-version) · [참조 수명](disk-storage-design.md#undo-lifecycle)

<a id="scope"></a>
## 1. 목적·공급·현재 상태

mutable page 위에서 snapshot과 참조 수명을 보존하고, 충돌을 명시적으로 종료하며, 예약된 rollback·flush가 진행할 수 있는 동기화 경계를 만든다. 3.10.1은 guard/rank·snapshot/publication/registry·transient pin·FIFO progress turn의 primitive 공급이다. 3.10.2는 3.06/3.09의 해당 경로와 3.11.1의 commit 공개를 소비하여 두 격리 수준·관측 행 충돌·deadlock/취소를 실제 거래에 연결한다.

primitive의 수명·순서·thread 검증은 dirty buffer·undo·commit 전체 완료를 기다리지 않는다. 반대로 guard 단독 검증은 reader/writer/ager·실제 rollback·durable 공개 통합 인수가 아니다. [snapshot 부분 모델](dev3-snapshot-model.md)과 [전체 모델 계획](../plans/dev3-implementation-plan.md#state-model)의 원래 결과는 해당 source와 유한 범위의 증거로 보존한다.

아래 상태명은 설계 표기다. 채택된 잠금 순서와 가시성 의미는 유지하며 정확한 Rust guard/API·rank 표현·K·slot 수·오류 우선순위는 [착수 전 동결](#freeze)에 남긴다. 기존 DEV2 publication/retention 경로를 이름만으로 DEV3 공급이라고 간주하지 않는다.

<a id="requirements"></a>
## 2. 요구 ID

| 요구 ID | 개발 명세 | 인수·소비 |
| --- | --- | --- |
| 3.10-R1 | 적용 관계는 version-edit gate 아래 직렬화. tree/page/append/registry의 순서와 try 실패 cleanup을 하나의 guard 계약으로 제공 | 3.04/05/06/09, DS04/06 |
| 3.10-R2 | snapshot q 선택부터 horizon 등록까지 gate 연속 보유. 미등록 q를 사용 가능한 view로 반환하지 않음 | DS04·M02 |
| 3.10-R3 | horizon은 `H=min(published Q, 등록 q들)`이며 빈 registry면 H=Q. status11/frontier10에서도 q10 재구성 가능 | DS04·M02 |
| 3.10-R4 | snapshot guard 인계 중 기존 소유를 유지. transient UndoRef/TxnRef pin은 source latch 해제 전 등록하고 다음 pin부터 이전 pin으로 안전하게 인계 | DS04·M02, 3.09/14 |
| 3.10-R5 | ReadCommitted는 statement snapshot, 기본 Serializable은 transaction snapshot과 table/catalog 검증. 두 수준 모두 own writes와 stable cursor 수명을 유지 | DS06·KU10 |
| 3.10-R6 | UPDATE/DELETE의 첫 변경 전 모든 X lock 획득 경로에서 opaque observation 비교. mismatch/삭제는 전체 거래 SerializationConflict | DS06·KU10 |
| 3.10-R7 | row/key transaction lock과 content latch를 구분. wait-for cycle의 최대 TxnId victim을 전체 undo한 뒤 lock 해제 | DS06·KU10 |
| 3.10-R8 | 예약 rollback/유지보수는 K 뒤 FIFO turn으로 진행. 준비 중 기존 reader·전용 flusher를 허용하고 적용 단계에서만 content drain | DS03/06·M03/M06 |
| 3.10-R9 | lock/registry/waiter/ticket·frame·workspace의 자원 예산을 effect 전 확보. 부분 pin·상위 lock·maintenance workspace를 보유한 turn 대기 금지 | F05·DS03 |
| 3.10-R10 | fence/poison·불명 I/O·rollback 실패를 정상 취소/ABORT로 낮추지 않음. snapshot 강제 만료나 rollback reserve 대여로 압력 해소 금지 | DS03/04/06 |

<a id="ownership"></a>
## 3. 입력·출력·소유와 잠금 지도

| 논리 capability | 입력·반환 | 수명·실패·소유 |
| --- | --- | --- |
| 적용 guard | 사전 예약한 작업·전체 page 집합 → 정해진 순서의 gate/latch | 적용 중 I/O/allocation/quota/transaction 대기·callback 없음. 추가 page 필요 시 전체 해제 후 준비로 복귀 |
| snapshot guard | 열린 DB identity·예약 registry slot → 등록된 q의 view | 마지막 소유까지 horizon 등록 유지. q 값 복사만으로 guard가 되지 않음 |
| reference pin | source latch 아래 복사한 exact UndoRef/TxnRef와 사전 예약 pin slot → generation 재사용 방지 소유 | target load는 latch 밖. 영속 incoming count나 snapshot guard를 대신하지 않음 |
| row/key lock owner | transaction·stable RowUID 또는 index generation+encoded key → 배타 lock | 거래 종료까지 유지. statement rollback으로 이전 lock ledger를 복원하지 않음 |
| row observation | 실제 statement read 결과 → opaque identity | DB/timeline/open·table generation/RowId·statement token·LogicalRowVersion에 결합. caller 조립 불가 |
| progress ticket | 예약 rollback/유지보수 작업 → FIFO 준비/적용 권한 | ticket은 I/O 중 보유하는 mutex가 아님. 선택된 owner만 공유12MiB workspace 획득 |
| wait-for owner | bounded transaction graph·대기 요청 → 대기/획득/victim 결정 | graph leaf lock 안에서 undo·I/O·상위 잠금 획득 금지. victim 논리 작업과 예약을 3.09로 인계 |

```mermaid
flowchart TD
  C[Commit coordinator] --> V[Version edit gate]
  V --> T[Tree gates: ObjectId와 Generation 순]
  T --> P[Page latches: FileId page incarnation 순]
  P --> W[WAL append gate]
  W --> R[짧은 ATT DPT reference registry leaf]
  V --> Q[Publication lock: q 복사 뒤 해제]
  Q --> S[Snapshot 또는 horizon registry 접근]
  C --> PUB[적용 latch 해제 후 frontier publication]
```

그림은 모든 경로가 모든 lock을 잡는다는 뜻이 아니다. snapshot은 coordinator/tree/page/append를 요청하지 않는다. `version gate → publication 해제 → registry`에서 publication과 registry를 동시에 보유하지 않는다. commit은 status 적용 뒤 tree/page/append/registry와 version gate를 놓고 coordinator 아래 publication을 수행한다. publication lock을 가진 채 version gate를 요청하지 않는다. buffer map/예약 잠금은 적용 구간과 함께 잡지 않는다. reference pin 등록은 source content latch에서 아래 registry로 향하며 그 안에서 다시 상위 gate를 요청하지 않는다.

<a id="snapshot"></a>
## 4. snapshot·horizon·참조 pin 알고리즘

### 4.1 최초 snapshot 획득

1. snapshot/registry slot과 guard 메모리를 예약한다. 새 snapshot은 turn의 신규 적용 admission에 참여한다. admission/gate 대기는 coordinator/publication/tree/page/append/registry 잠금과 page pin을 보유하지 않고 수행한다.
2. version-edit gate를 획득한 뒤 publication lock에서 DB/timeline/open identity와 published q를 복사한다. 이 q 읽기가 획득의 선형화 시점이다. publication lock만 해제하고 gate는 계속 보유한다.
3. registry leaf lock에서 예약 slot에 그 q의 horizon 소유를 등록한다. 등록까지 allocation·I/O·callback·다른 admission 대기를 하지 않는다. registry lock과 gate를 해제한 뒤 usable guard를 반환한다.
4. 실패/취소는 사용 가능한 미등록 q나 guard를 반환하지 않고 미소비 예약을 정리한다. 손상/poison은 정상 용량 부족과 구분하며 보수적인 기존 보존 소유를 임의 제거하지 않는다.

```mermaid
sequenceDiagram
  participant R as Reader
  participant V as Version gate
  participant P as Publication
  participant G as Registry
  participant A as Ager
  R->>V: gate 획득
  R->>P: published q10과 open identity 복사
  P-->>R: publication lock 해제
  Note over R,V: q 선택 뒤에도 gate 연속 보유
  A->>V: cut 적용을 위해 대기
  R->>G: 예약 slot에 horizon10 등록
  G-->>R: 등록 완료와 registry 해제
  R-->>V: gate 해제
  V-->>A: gate 획득 가능
  A->>P: 현재 published Q 복사 후 해제
  A->>G: 등록 q10과 별도 보존 소유 확인
  Note over A,G: q10을 복원하는 값과 link 보존
```

이 규약은 Serializable begin, ReadCommitted begin_statement, 짧은 catalog snapshot에 공통이다. 같은 primitive의 모델을 이름만 바꿔 여러 새 결과로 집계하지 않고 실제 각 호출 경로가 이를 사용하는지를 통합 시험에서 확인한다.

### 4.2 horizon 판정·guard 인계

1. aging은 version gate를 얻고 tree/page/append/registry 이전에 publication lock에서 Q를 읽고 해제한다. registry에서 등록 q들과 rollback/객체/backup 소유를 확인한다.
2. reader가 없어도 H=Q다. status가 Committed11이고 frontier가10이면 새로운 reader는10을 얻으므로 A@10 복원에 필요한 undo/객체를 보존한다. 미공개 status q11이나 무한대를 대신 쓰지 않는다.
3. H는 snapshot 요구의 경계이며 `record.q≤H`만으로 cut 가능하지 않다. 필요한 모든 snapshot 재구성과 별도 incoming edge/rollback/transient pin 조건을 함께 확인한다. gate 밖 후보는 실제 cut/reuse마다 다시 검사한다.
4. Serializable statement/cursor는 transaction guard를 끊지 않고 공유한다. 새 slot으로 인계하면 기존 등록을 유지한 채 gate 아래 새 등록을 만들고 그 뒤 old 등록을 해제한다.
5. 마지막 guard 해제는 registry leaf lock만으로 보존 요구를 줄인다. 이미 놓은 old q를 재등록하지 않는다. ReadCommitted의 다음 statement는 최신 published q를 새로 획득한다. Fenced 상태에서는 새 snapshot admission과 회수를 진행하지 않는다.

### 4.3 source latch에서 대상 pin으로 인계

1. read 진입에서 이동용 pin slots를 예약한다. source header/undo record의 content latch 아래 exact UndoRef/TxnRef를 복사한다.
2. latch를 놓기 전에 I/O 없는 bounded registry에 대상의 pin을 등록한다. source latch를 해제하고 target page를 load한 뒤 exact owner/generation을 검산한다.
3. 다음 edge를 따라갈 때 새 pin을 먼저 등록하고 이전 pin을 해제한다. 이력 길이만큼 pin을 누적하지 않는다. 동시에 필요한 이동용 pin 수는 실제 state/API의 F05로 동결한다.
4. referrer의 영속 edge를 cut하는 것과 이미 읽은 target을 재사용하는 것은 별도다. cut 후에도 transient pin이 남으면 대상 재사용을 막아야 한다. snapshot이 없어졌다고 살아 있는 transient pin을 제거하지 않는다.
5. crash 뒤 transient pin은 사라지지만 durable edge/count/rollback/queue 소유는 3.12에서 복원한다. runtime pin 상태를 disk incoming count로 합치지 않는다.

<a id="isolation"></a>
## 5. 격리·관측 버전·거래 잠금

### 5.1 두 격리 수준

| 구분 | snapshot·읽기 | commit/충돌 검증 |
| --- | --- | --- |
| ReadCommitted | statement 진입마다 published q를 등록. 같은 statement의 scan/mutation은 같은 token, own writes는 자기 변경으로 해석 | row X lock 후 observation 비교와 latest committed+이전 성공 statement를 포함한 transaction 전체 own 최종 상태의 UNIQUE. 서로 다른 행·비충돌 key writer는 함께 성공 가능 |
| Serializable | 기본 모드. transaction 시작 q를 유지하고 statement/cursor가 같은 소유를 공유 | read/write table·absence/range의 generation과 catalog namespace/generation을 등록. coordinator 아래 해당 마지막 committed 변경 q≤start_q 검사 |

가시성 resolver는 Committed(q)와 TxnRef/status를 구분하고 다른 거래의 미완료/나중 commit 효과를 undo로 제거한다. status가 먼저 committed여도 commit_q>snapshot_q이면 새 값을 읽지 않는다. row/index/catalog는 같은 transaction 상태와 frontier 공개 계약을 사용한다. own writes와 undo before-image의 상세 판정은 3.06/3.09와 연결하며 새 별도 visibility 알고리즘을 복제하지 않는다.

Serializable은 own writes를 validation의 외부 변경에서 제외한다. 성공 commit은 변경 table q를 전진시킨다. 독립 table writer는 모두 성공할 수 있지만 같은 table의 다른 행은 보수적 false conflict가 가능하다. DB 전체 q 동일성으로 검증 범위를 확대하거나 table validation을 old snapshot 조회만으로 대체하지 않는다. read-only 경로를 포함한 실제 API별 validation 수신은 F02/F06에서 owner 의미에 맞춰 확인한다.

### 5.2 관측 행 버전 비교

1. 실제 statement read에서 engine이 observation을 발급한다. 동일 bytes의 비교값이나 caller가 조립한 RecordVersion을 받는 API로 대체하지 않는다. native 단건 변경도 같은 statement view에서 기대 버전을 얻는다.
2. stable RowUID X lock을 얻은 뒤 해당 row의 첫 변경 전에 현재 terminal/own 논리 버전과 비교한다. 대기한 lock, 즉시 얻은 lock, 이미 가진 lock 모두 같은 검사를 수행한다.
3. 불일치나 삭제이면 전체 거래 SerializationConflict 경로로 전이한다. predicate 재평가·자동 mutation 재전송·최신 버전으로 기대값 덮어쓰기를 하지 않는다. 3.09의 전체 undo 완료 전에는 성공 abort를 응답하지 않는다.
4. 비교를 통과한 lock은 변경과 거래 종료까지 유지한다. before/after의 물리 위치·undo head 검산도 별도로 수행한다. split/compaction/q stamping은 논리 identity를 유지하고, 같은 bytes의 사용자 UPDATE는 새 identity를 만든다. undo는 이전 논리 identity를 복원한다.
5. 새 RowId INSERT는 기존 observation 대신 RowId 신규성과 final UNIQUE를 적용한다. 앞선 성공 statement가 만든 own-write 논리 버전을 현재 statement view에서 다시 관측하여 현재 statement에 결합한 observation을 얻을 수 있다. 이전 statement token/observation 자체를 재사용하지 않는다. 이후 own mutation이 old cursor를 무효화하는 private revision 경계는 함께 고정한다.

### 5.3 row/key lock·deadlock·취소

1. transaction lock wait는 page/tree latch·WAL append·publication lock 밖에서 수행한다. unique 영향 old/new key는 정렬해서 잠그고 거래 종료까지 보유한다. all-null 예외 key는 unique conflict lock에서 제외한다. final uniqueness 자체는 3.07이 담당한다.
2. 최대32 transaction의 bounded wait-for graph에 현재 대기를 등록하고 cycle을 검사한다. cycle의 가장 큰 TxnId를 victim으로 정한다. exact 총순서·요청 generation·stale edge 처리·victim 중복 선택 방지는 F02에서 고정한다.
3. victim 결정을 graph lock 아래 짧게 기록한 뒤 lock을 해제하고 3.09로 전체 rollback 소유·예약을 넘긴다. graph lock 안에서 CLR·I/O·다른 transaction 종료를 기다리지 않는다.
4. timeout/cancel도 실제 undo 완료 뒤 결과를 확정한다. durable abort-end·terminal 상태 확인 전 row/key locks를 풀지 않는다. rollback 실패는 Fenced/RecoveryRequired이며 lock 해제로 성공을 꾸미지 않는다.
5. statement 오류 rollback은 전체 abort와 구별한다. 이전 statement와 전체 abort 예약을 유지하며 statement 중 얻은 retained lock·WAL/CLR charge를 mark 숫자로 되감지 않는다. commit attempt 이후 cancellation/UNKNOWN 경계는 3.11의 계약을 소비한다.

<a id="progress"></a>
## 6. FIFO progress turn 설계

```mermaid
stateDiagram-v2
  [*] --> FastTry: 일반 경로의 제한된 try
  FastTry --> Released: bounded 적용 성공
  FastTry --> Queued: 예약 작업의 K 소진
  Queued --> PrepareTurn: FIFO head 선택
  PrepareTurn --> ApplyTurn: 전체 입력과 pin 준비 완료
  ApplyTurn --> Released: bounded WAL CLR 또는 image copy
  Released --> [*]: content admission 재개 후 후속 I/O
  Queued --> Fenced: shared state 실패
  PrepareTurn --> Fenced: I/O 또는 불변식 실패
  ApplyTurn --> Fenced: 부분 적용 실패
```

공유12MiB maintenance workspace를 쓰는 작업은 빠른 try 경로부터 먼저 turn에 참여한다. 그림의 FastTry는 workspace를 보유하고 ticket을 기다릴 수 있다는 뜻이 아니다. foreground retry 한도와 예약 작업의 K 뒤 진행 전환은 F02에서 구별한다.

1. ticket 요청/대기는 coordinator/version/tree/page/append/registry lock 밖이다. 대기자는 page pin과 실제 공유 workspace를 반환하고 자기 자원 예약 token·논리 작업 소유만 유지한다. 이미 소유한 transaction row/key lock은 종료 규약에 따라 유지하지만 turn 안에서 새 transaction lock을 기다리지 않는다.
2. FIFO head는 신규 foreground/다른 maintenance 적용 진입을 닫고 기존 적용 구간을 drain한다. 신규 snapshot 등록도 여기 포함한다. 기존 reader의 content 접근과 별도 예약 flusher는 계속 허용한다.
3. 구조가 더 바뀌지 않는 상태에서 head가 재탐색하고 전체 page 집합을 load/pin한다. 선택된 owner만 maintenance workspace를 얻는다. partial pin을 보유한 추가 frame 대기 금지와 flusher 전용 자원은 계속 적용한다. I/O 중 turn 소유는 admission 상태이며 상태 mutex를 잡고 있지 않는다.
4. 준비가 끝나면 신규 reader/flusher content 진입도 잠시 닫고 기존 content 구간을 drain한다. 유한 content 구간에는 I/O·callback·다른 admission 대기가 없다.
5. 공통 lock 순서로 한 bounded WAL/CLR 적용 또는 flush image copy를 수행한다. latch와 turn을 모두 해제하여 content admission을 연 뒤 sync/I/O를 수행한다. 여러 CLR이면 매 단계 ticket을 양도한다.

종료하는 I/O와 공정한 actor 실행 아래의 진행을 검증한다. 모든 try 순간을 새 reader가 선점하는 공정한 starvation schedule도 drain 뒤 배제해야 한다. 무제한 try loop, 준비 전부터 flusher 차단, 상위 lock을 가진 ticket 대기, workspace를 가진 admission 대기는 허용하지 않는다. 모델 depth16까지 오류가 없다는 결과는 진행 증명이 아니며 fair cycle 검산/감소 증명과 실제 thread witness를 따로 남긴다.

[Commit 설치 장벽](disk-storage-design.md#commit-installation-order)은 turn과 별도 소유다. 물리 WAL sync 뒤에도 미설치 Commit이 있으면 다른 page-effect producer는 stage를 기다리되 turn·pin·공유 workspace를 반환한다. 이미 FIFO head로 선택된 maintenance도 장벽을 기다리며 head를 점유하지 않고 양도·재진입하여 Commit continuation이 자기 장벽을 통과해 설치를 마칠 수 있게 한다. 기존 reader·이전 image의 전용 flusher는 계속 허용한다. F02의 ticket/취소/깨움 규약과 NT10/11에 이 순환의 부정 사례를 포함한다.

<a id="resources"></a>
## 7. 자원·오류·복구 경계

| 소유 | F05에서 계산할 항목과 반환 |
| --- | --- |
| 거래 잠금 | 최대32 거래는 상한이며 최대 요청32개 동시 admission 보장이 아님. row/key entry·key bytes·owner/waiter·wait-for graph·victim 작업 메모리를 포함 |
| snapshot/registry | user snapshot32와 기존 backup/checkpoint 별도 소유, guard 인계의 old/new 동시 slot, reference 이동용 pin·entry 세대. 무한 grow 금지 |
| turn/admission | ticket queue·active apply/content counter·cancellation bookkeeping·진행점. bounded ticket 발급과 counter overflow 처리·poison cleanup 필요 |
| page/workspace | buffer4/16/64MiB 안 전체 적용 pin, metadata/cache8MiB 안 registry/lock map, private8MiB/거래·총64MiB, flush4MiB와 단일 maintenance12MiB의 실제 중첩 |
| 종료 | statement 실패에도 retained row/key lock·undo/WAL 소유 유지. victim/취소가 기존 abort 예약을 인계받고 새 foreground 예산을 요구하지 않음 |

예상 slot/lock/메모리 부족은 첫 effect 전에 명시 거절한다. 이미 admission된 rollback을 일반 BufferBusy로 포기하지 않는다. 장기 snapshot은 시간만으로 강제 만료하지 않으며 quota 부족은 새 forward admission을 닫고 owner/부족 자원을 bounded 진단으로 알린다. poison·필수 pin invariant 실패·불명 I/O는 원래 cause/effect/certainty를 보존하며 공통 fence로 인계한다.

runtime lock·snapshot·transient pin은 crash 뒤 자동 재생성할 영속 edge가 아니다. 3.12는 durable status/undo/head/obligation으로 loser를 처리하고 READY 전까지 admission을 닫는다. 이 작업은 recovery 완료나 live lock 재구성을 독자적으로 선언하지 않는다. 성공 ABORT/commit ACK는 3.09/3.11의 영속 장벽 이후만 가능하다.

<a id="work"></a>
## 8. 하위 구현·완료 경계

| 기존 ID | 공급·산출물 | 완료 조건 |
| --- | --- | --- |
| 3.10.1.a guard/rank·잠금 기반 | F02와 하위 동기화 → owner guard·적용 rank·try 실패 전체 cleanup·bounded transaction lock primitive | 실제 API 수명/오류·역순/승격 거절·thread 경합. dirty/undo/commit 전체를 선행으로 요구하지 않음 |
| 3.10.1.b snapshot/publication/registry·transient pin | .1.a → q 선택/등록 gate, guard handoff, source-latch pin | publication/registry 비동시 보유·q10 보호·pin 동안 generation 보호. 실제 대상 연결은 소비 leaf에서 수행 |
| 3.10.1.c FIFO turn·admission/drain | .1.a/b의 해당 공급 → 두 단계 turn·workspace·flusher 진입 규칙 | turn 자체의 progress/thread·오류 cleanup. 실제 flush/CLR 진행 인수는 3.05/3.09와 별도 연결 |
| 3.10.2.a 두 격리·statement snapshot | 3.06/3.09의 해당 변경·3.11.1 + primitive | RC 두 statement·동일 statement 안정, Serializable table/catalog validation·own writes·공개 사이 보호 |
| 3.10.2.b 관측 행 버전 | .2.a와 row observation/change 공급 | 즉시/대기/이미 보유 X lock, native 단건·scan 변경에서 같은 충돌 의미. 전체 abort 결과 확인 |
| 3.10.2.c deadlock·취소/전체 undo | row/key lock·3.09.2/3·3.11.1의 종료 경계 | 최대 TxnId victim·timeout/cancel 전체 undo와 terminal 뒤 lock 해제, 실패 시 fence·예약 인계 |

transaction/lock/publication 공통 의미는 한 owner가 조정한다. 파일이 나뉘었다는 이유로 동일 rank·admission·horizon 의미를 서로 다른 구현자가 독립 변경하지 않는다.

<a id="acceptance"></a>
## 9. 독립 thread·통합 인수

다음 case의 실행 상태는 NOT_RUN이다. 모델/primitive/실제 thread/실제 disk 이력을 구분하고 barrier 도달·owner/rank·등록·반환·expected/actual을 기록한다. 시간 지연만으로 원하는 interleaving이 발생했다고 추정하지 않는다.

| Case | 고정해야 할 schedule·독립 판정 | 요구·인수 |
| --- | --- | --- |
| C10-01 | status11이 이미 설치된 상태에서 q10 선택 직후 reader pause → writer frontier11 → ager cut 시도 → reader 등록. 등록 전 ager gate 진입 불가, q10=A | R2, DS04·M02 |
| C10-02 | status11 설치·frontier10·빈 registry → ager → 새 snapshot. H10과 A 보존, frontier11/마지막 q10 소유 해제 뒤 eligible 회수 | R3, DS04 |
| C10-03 | Serializable begin·RC statement·짧은 catalog snapshot의 실제 호출을 C10-01/02에 연결. 미등록 view 사용 mutant 검출 | R2/5, DS04/06 |
| C10-04 | guard handoff의 old 등록 해제 전후 barrier·취소·slot 부족. 적어도 한 등록 소유 유지, 실패 예약 반환, old q 재등록 금지 | R2/4, DS04 |
| C10-05 | UndoRef/TxnRef 복사→pin→unlatch→stamp/cut/reuse→target load. pin-before-unlatch 및 새 pin-before-old-release mutant 검출 | R4, DS04·M02 |
| C10-06 | 반대 발견 순서의 page 집합·shared→exclusive 요구·try 실패·partial pin 부족. rank/전체 cleanup, latch 안 I/O/대기 없음 | R1/9, M03·DS03 |
| C10-07 | 매 try 순간 reader가 선점하는 공정한 schedule. K 뒤 head/prepare/apply/drain 도달과 bounded 작업 완료 | R8, M03/M06 |
| C10-08 | dirty frame 부족에서 turn 준비, 전용 flusher가 필요한 page를 비움. 준비 중 flusher 차단 mutant는 progress 실패 | R8/9, 3.05·DS03 |
| C10-09 | 여러 maintenance와 foreground가 경쟁, 한 CLR마다 ticket 양도. workspace 소유 하나·FIFO 반환 순서·새 snapshot admission 구분 | R8/9, DS03/06 |
| C10-10 | RC statement1의 고정 결과→다른 commit→statement2. 한 statement 안정, 다음 q 갱신, own 성공 statement 보존 | R5, DS06·KU10 |
| C10-11 | Serializable 독립 table 두 writer 성공, 같은 table false conflict, absence/range/write-skew/catalog 변경 충돌 | R5, DS06·KU10 |
| C10-12 | A 관측→B UPDATE/DELETE commit/unlock→A 즉시 X lock. same-bytes UPDATE 포함, mismatch는 전체 abort. 대기·already-held 경로도 비교 | R6, DS06·KU10 |
| C10-13 | 다른 open/table/RowId/statement observation, 앞선 statement의 own-write 버전을 현재 statement에서 다시 관측, split·compaction·stamp. 이전 token 재사용 거절·논리 사용자 변경만 identity 변경 | R6, 3.06·KU10 |
| C10-14 | row/key lock cycle과 stale waiter/중복 victim 경쟁. 고정 TxnId 최대 victim 선택·전체 undo·terminal 뒤 unlock | R7, DS06 |
| C10-15 | lock wait timeout/cancel·rollback 중 I/O 실패·commit attempt 이후 취소. 규정된 전체 undo 또는 UNKNOWN/fence, 거짓 ABORT 없음 | R7/10, 3.09/11 |
| C10-16 | slot/ticket/lock/frame/workspace 경계−1/동일/+1·32거래 제한·반복 statement 실패. ledger/abort 예약 보존·long snapshot 강제 만료 없음 | R9/10, DS03/04/06 |

독립 기대값은 A@10/B@11 같은 고정 이력, explicit wait-for graph, page/lock 소유 trace에서 얻는다. candidate visibility/lock scheduler 출력을 정답 계산에 재사용하지 않는다. primitive 시험에서 실제 disk를 제공하지 않았다면 그 사실을 표시한다. 후속 제품 변경 때 실제 diff에 관련된 새 경로와 남은 의무만 선택하며 이미 검증한 무변경 모델·하위 suite를 반복하지 않는다.

<a id="sources"></a>
## 10. 실제 소스 진입점·수신 분류

| 파일·symbol | 현재 범위·주의 |
| --- | --- |
| [transaction.rs](../../crates/engine/src/transaction.rs): `VolatileDatabase`, `Transaction`, `Coordinator` | 기존 volatile/private-root 거래 조립. DEV3 row/key lock·두 격리·observation·FIFO turn 구현으로 승계하지 않음 |
| [transaction/types.rs](../../crates/engine/src/transaction/types.rs): `TxnId`, `TransactionError`, `TransactionMode` | identity·효과/확실성/재시도 의미 수신 후보. 현재 enum/API에 DEV3 Isolation·CursorInvalidated가 존재한다고 가정하지 않음 |
| [publication.rs](../../crates/engine/src/publication.rs): `Publication::{snapshot,replace}`, `CommittedRoot` | 현재 Arc 기반 immutable Root. DEV3의 작은 frontier descriptor·q/등록 gate와 다른 공급 |
| [durable/retention.rs](../../crates/engine/src/durable/retention.rs): `Retention`, `Pin` | 기존 파일 보존 ledger. DEV3 registry/rank·incoming edge·transient pin을 대신하지 않음 |
| [storage/read_buffer.rs](../../crates/engine/src/storage/read_buffer.rs): `PagePin`, `PageReadGuard` | selected clean page의 실제 pin/read 수명. dirty 적용·global admission/drain 연결은 추가 구현 |
| [storage/session_fence.rs](../../crates/engine/src/storage/session_fence.rs): `SessionFence`, `UnwindFence` | 현재 저장 세션·reader의 permanent fence. 거래/turn 전체로 확대할 때 owner 수신과 오류 연결 필요 |
| [storage/transaction_record.rs](../../crates/engine/src/storage/transaction_record.rs): `TxnRef`, `LogicalRowVersion`, `VersionStamp` | 표현만 제공. status load·observation issuance·snapshot visibility는 후속 |
| [dev3_snapshot_model.rs](../../crates/testing/reference/tests/dev3_snapshot_model.rs), [dev3_progress_model.rs](../../crates/testing/reference/tests/dev3_progress_model.rs), [dev3_reservation_model.rs](../../crates/testing/reference/tests/dev3_reservation_model.rs) | 독립 유한 모델의 실제 진입점. 실제 Rust guard/OS thread·파일 효과 검증으로 주장하지 않음 |

<a id="freeze"></a>
## 11. 착수 전 추가 동결

| 항목 | 필요한 결정·검토 자료 |
| --- | --- |
| F02 guard/rank | 실제 symbol·lifetime·Send/Sync/재진입 범위·소유 이전, 역할별 rank와 금지 조합, try 실패 cleanup·poison/fence, no-allocation/I/O 적용 구간 |
| F02 snapshot/pin | registry slot identity·generation·handoff reserve, q 읽기/등록 선형화, unregistered view 차단, transient target 종류·pin 이전·마지막 해제와 reuse 동기화 |
| F02 turn | 유한 K·foreground 실패와 maintenance 전환 구분, FIFO ticket/cancel/overflow, 신규 apply/snapshot와 기존 content 구분, 두 drain 종료 조건·workspace 획득·실제 flusher 연결 |
| F02 거래 통합 | isolation API·table/catalog read-set와 q 저장·validation, observation 발급/검증·statement/private revision, TxnId 총순서·wait graph·victim/timeout/cancel 상태와 terminal 인계 |
| F03/F04 | 실제 barrier/cut·독립 이력·rank/graph/slot oracle·negative mutants, fair starvation schedule와 진행 판정, fault 후 fence/rollback 인수 |
| F05 | entry/waiter/ticket/guard 크기·최대 동시 슬롯·handoff 중첩·callback 없는 진단, 전체 pin/workspace/abort 예약과 지원 profile별 admission |
| F06/F07 | DEV2 재사용/adapt/전용/new inventory·실제 공급 source, 공통 transaction/publication 단일 owner와 소비자 수신·독립 검토·병합 순서 |

위 항목이 필요한 effect는 미동결 상태로 실행하지 않는다.

<a id="serializable-conflict-bound"></a>
## 비교 분석 후속 — Serializable 충돌 상한과 개선 조건

현재 table read-set validation을 유지한다. 같은 table의 서로 다른 행을 읽고 쓰는 k개 거래가 모두 snapshot q0를 잡은 뒤 commit 경쟁하면 첫 성공의 table write epoch q1>q0가 나머지 validation을 무효화할 수 있다. 모든 거래가 해당 table을 read-set에 등록하고 다른 실패가 없다는 고정 cohort에서 성공은 최대1개, 비율은 `1/k` 이하이고 k=32이면3.125%다. 이는 고정 cohort 반례이며 재시도·새 snapshot이 계속 생기는 실제 steady-state TPS나 모든 workload의 성공률이 아니다.

PF09의 최초 다중 거래 기준선은1/2/8/32 요청 × 독립 table/같은 table의 독립 행/실제 같은 행·key 충돌을 구분한다. true/보수적 conflict는 row ID가 다른지만 보고 분류하지 않는다. 독립 oracle가 읽은 값·범위·부재 predicate·unique key·catalog/schema 의존을 포함한 이력을 판단한다. 단순 Poisson 가정의 `P(conflict)=1−exp(−λ_T τ)`는 관측 설계용 민감도 식이며 실측 또는 직렬화 가능성 판정의 대용이 아니다.

미세 validation은 측정 뒤 별도 D2 후보다. 채택하려면 bounded row/range/absence·catalog 의존 추적, phantom/write skew·DDL 무효화, 추적 공간 초과 시 안전한 table validation fallback과 commit 순서의 증명을 먼저 제출한다. 기본 Serializable을 RC로 바꾸거나 read-set을 생략하여 성능 통과로 만들지 않는다. group commit 후보도 같은 batch의 앞선 성공을 뒤 거래 validation에 반영해야 한다. 상세 batch 장벽은 [commit 소유 문서](dev3-task-11-commit.md#commit-service-bound)를 따른다.

<a id="module-row-isolation"></a>
## 모듈 전환 후보 — 첫 Row 거래의 격리 공급

2026-10-26 · `D3-ROW-ISOLATION-001` · **D2 ACCEPTED / M2 완료 / 제품·시험 NOT_RUN**. 담당 `/root`, API 연결 `/root/module_boundary_survey`, 독립 검토 `/root/module_handoff_review`. [선정한 Missing INSERT·조회](dev3-module-consumers.md#profile)에 §5.1의 기본 Serializable과 ReadCommitted를 실제 공급하기 위한 채택 계약이다. 일반 기존-key UPDATE/DELETE·index lock/wait-for는 제외되지만 기본 격리 의미는 제외하지 않는다. 구체 Rust 수명과 호출은 [원 경계 API](dev3-module-boundaries.md#api-candidates)에 둔다.

### 실제 소유와 RAM 배치

기준 source `b7ce51d`의 [`BoundVisibility`](../../crates/engine/src/storage/wal_io/plan4_retention/visibility.rs)는 원 Q의 publication mutex와 snapshot/reference registry를 소유한다. 원 [`RetentionControl`](../../crates/engine/src/storage/wal_io/plan4_retention/control.rs)은 유일 writer가 가변 대여한다. 이 두 소유를 유지하며 다음 disjoint byte loan을 원 metadata/cache8MiB에서 추가 배정한다. 새 전역 owner·Q 사본·독립 transaction manager를 만들지 않는다.

| 배치 | 정확한 범위·의미 |
| --- | --- |
| table/catalog epochs1600B | header64+32entry×48. header의 `[0,8)`은 catalog namespace epoch, `[8,16)`은 등록 table 수, 나머지 zero. entry는 `[0,8)` state+reserved, `[8,32)` ObjectHandle24, `[32,40)` last committed change q, `[40,48)` reserved0. state는 Free/Reserved/Published를 구분 |
| isolation ledger4160B | header64+32slot×128. header의 u64는 다음 발급 generation@0·사용 slot 수@8·장기 handle source byte 사용량@16·짧은 operation source byte 사용량@24이며 `[32,64)`은 zero. slot은 phase@0, isolation@1, actor kind@2, catalog read/write flags@3, table read mask:u32@4, write mask:u32@8, 장기 source byte 사용량:u32@12, generation:u64@16, start_q:u64@24, actual TxnRef48@32..80, active statement sequence:u64@80, statement mark의 canonical Option<UndoRef>40@88..128(None은 zero) |

epoch loan은 원 publication mutex가 Q와 **함께** 보호한다. registry mutex를 추가로 동시에 잠그지 않는다. `RetentionControl`의 원 mutable 부분을 `RetentionLedger`로 분리하고, 같은 control 소유 아래 `Mutex<IsolationLedger>`를 둔다. split의 MutationPort는 `&mut RetentionLedger`와 `&IsolationLedger mutex`, ReadPort는 그 **같은** isolation mutex를 받는다. 원 ATT padding의 zero 검사를 깨거나 두 ledger에 같은 원 상태를 복제하지 않는다. ledger의 TxnRef는 actual actor와 연결하는 identity이며 영속 descriptor/status의 별도 가변 사본이 아니다.

slot kind는 writable actual actor와 read-only transaction을 구분한다. read-only actor 영역은 zero이며 slot generation·원 origin이 identity다. 신규 slot은 checked generation 발급 뒤에만 사용할 수 있고 MAX는 새 admission을 거절한다. 반환 때 generation을 지우거나 재사용하지 않는다. table slot은 이번 open에서 evict/reuse하지 않으며 DROP/기존 identity 교체는 이 profile 밖이다. first extent의 dynamic55page에서 table당 실제 pair2개가 필요하므로 table 수≤27이고32entry에 들어간다. 이 산술로 Status/Undo의 추가 capacity를 약속하지 않는다.

실제 fresh/READY exclusive activation에서 원 history/replay·Catalog/table/anchor identity를 검산하여 기존 table entry를 만들고 각 epoch와 catalog epoch를 당시 Q로 초기화한다. 이전 open의 transaction/view는 재사용할 수 없으므로 이 보수 초기화는 과거 read-set을 잃지 않는다. 추정 q·raw handle·현재 RowLeaf의 최대 stamp만으로 등록하지 않는다. activation 중 오류는 가짜 READY를 반환하지 않는다. epoch/isolation loan은 metadata이고 disk wire 변경이나 recovery ATT의 새로운 영속 read-set이 아니다.

현재 [C1 실제 Catalog epoch 공급](../evidence/module-independence-survey-20261026.md#c1-epoch-activation)은 fresh 및 최종 VERIFY·STABILIZE 이후 READY 직전 seeding, 실제 CREATE Reserve/Cancel/CLR, 원 ledger 변경목록과 installed digest/q에 결합한 Commit 공개까지 연결했다. cleanup 최초 binding은 미활성이며 replay 반환·종료 성공 뒤만 활성화한다. Reserved는 아직 CheckedTable/read-mask로 노출하지 않으므로 Cancel/CLR 이후 재사용은 이 제한 범위에 한한다. own-created table 관측·거래/statement 공급과 함께 slot 수명 인수를 추가해야 한다. 기존 actual Catalog producer는 CREATE undo 없는 Commit을 거절한다. queue/core 관측을 live 지원으로 해석한 앞선 판단을 정정하며, 성공하는 빈 Commit 및 Serializable 권한 소비는 후속 공급이다.

### 거래·statement·자동 관측 등록

sealed transaction capsule이 원 origin·isolation slot/generation·actual actor를 결합한다. Serializable capsule은 transaction 시작에 얻은 **실제 SnapshotGuard 하나**를 종료까지 소유한다. statement는 그 등록을 borrow하며 새 q를 선택하거나 old q를 놓고 재등록하지 않는다. ReadCommitted는 statement마다 현재 Q의 새 guard를 얻고 성공/실패 statement 종료에서 해제한다. 같은 actor의 active statement는 하나이며 statement token·revision은 [행 owner](dev3-task-06-tree-rows.md#module-statement-cursor)를 따른다. capsule을 control 내부에 저장해 자기 visibility field를 참조하는 자기참조 구조를 만들지 않는다.

1. C는 실제 table source를 읽기 전에 publication 아래 CheckedTable의 원 origin/handle에 대응하는 table slot을 확인하고 publication lock을 놓는다. slot 번호는 권한이 아니며 이 preflight만으로 lookup 성공이나 사용 가능 table을 반환하지 않는다.
2. 실제 Catalog/table/anchor/source 검산이 같은 identity와 statement를 확인한 뒤, C의 source adapter가 leaf isolation mutex 아래 해당 read bit를 등록한다. 값·부재·range·EOF를 사용자에게 반환하기 **전** 등록한다. source latch 아래 leaf 등록은 허용하되 잠금 안에서 publication/version gate·I/O·allocation·대기를 요청하지 않는다. 실제 Catalog 이름/객체 조회는 결과가 부재인 경우에도 catalog read flag를 등록한다.
3. CheckedTable의 재사용도 실제 open/table/schema/anchor와 snapshot 가시성을 검산하고 table/catalog 의존을 자동 등록한다. caller가 handle을 보유했다는 이유로 이를 생략하지 않는다. RowId만으로 조회해도 actual table 의존은 남는다. C가 발급한 source receipt만 등록하며 A/B가 임의 table mask를 제출하거나 지울 API는 없다.
4. RowReserve/Forward의 실제 table 검산·권한 수신이 write bit를 자동 등록한다. 성공 statement, 실패 statement·취소·rollback에서 이미 관측한 table/catalog read 및 write bit를 지우지 않는다. 보수적 false conflict는 허용하며 rollback으로 transaction snapshot·read-set을 처음 상태로 되돌리지 않는다.
5. origin/generation/active statement mismatch는 effect 전 거절한다. 관측 등록 이후의 요청 오류는 등록을 보존하고 정상 snapshot cleanup을 수행한다. poison·미정 mutation·cleanup 실패는 원 fence와 resolve 의무다. Drop에서 Commit·I/O·숨은 abort를 수행하지 않는다. 미종료 writable capsule을 버려 healthy actor를 잃는 경로는 fence/복구로 닫는다.

독립 snapshot 조회 API는 해당 q의 조회 보장을 제공한다. 이를 read-only **transaction 완료**로 표시하려면 같은 capsule·자동 read-set·아래 종료 검증을 거쳐야 한다. readonly·writable capsule의 현재 statement/cursor borrow가 살아 있으면 종료 소유를 소비할 수 없다.

현재 [C1 읽기 전용 수명](../evidence/module-independence-survey-20261026.md#c1-read-only-capsules)은 원 slot/slotgen·장기512B 비용·실제 Serializable 및 RC snapshot·statement sequence·checked finish/Drop을 공급했다. writable 요청은 효과 전 Unsupported다. guard를 외부에 노출하거나 legacy lookup을 거래 읽기로 연결하지 않았으며 자동 관측 등록·실제 conflict 인수는 C2/C3 후속이다. 빈 read-set 종료 성공을 Serializable 조회 기능 완료로 표시하지 않는다.

후속 [Catalog statement 읽기](../evidence/module-independence-survey-20261026.md#c2-statement-reads)는 원 Full/Resident Scope와 실제 view를 연결하고 성공 Found/Missing 반환 전에 catalog read flag를 자동 등록한다. 원 slotgen/sequence를 매 호출에서 검산하며 Busy/FlushRequired/오류는 완료 관측으로 등록하지 않는다. statement 종료/Drop 후에도 bit는 원 거래에 남고 기존 readonly Serializable epoch 검증이 이를 소비한다. [한정 공급 결정](dev3-module-boundaries.md#catalog-statement-supply)에 따라 이 Catalog 기능의 신규8case를 포함한 runtime10/compiler3을 검증했으며 Row table read/write set·CheckedTable·writable 종료·전체 short/writer 상계의 공급은 미완료다. 과거 빈 read-set 결과를 새 관측의 결과로 바꾸지 않는다.

후속 [실제 빈 쓰기 capsule](dev3-module-boundaries.md#writable-empty-capsule)은 원 Status/Begin actor를 실제 slot에 귀속시키고 빈 statement·소비형 빈 abort를 공급하는 제한 단위다. Active1/MustAbort2/Aborted3 원 slot phase와 Cell을 함께 검산하며 writable 미종료 Drop은 fence한다. 자동 Status 선택·own-actor 읽기·일반 Row/CREATE mutation과 commit 인수는 남는다. [실행 증거](../evidence/module-independence-survey-20261026.md#c3-write-capsule)는 과거 readonly 결과와 구별한다.

### Commit 직렬화·공개와 오류

현재 source에는 별도 CommitCoordinator mutex가 없다. 실제 직렬화 권한은 **유일 MutationPort의 원 `&mut RetentionLedger`**다. 이 borrow를 validation→stage→durable→whole install→epoch/Q publication까지 한 호출이 보유한다. [현재 `CommitInstalling::finish`](../../crates/engine/src/transaction/concurrency/commit.rs)는 Q publish 전 Installation을 Open으로 돌리므로, 그 상태만을 Commit coordinator로 해석하지 않는다. split으로 두 writer를 생성하거나 publication 전에 가변 ledger 소유를 반환하지 않는다. read-only Serializable 종료도 같은 MutationPort를 통해 직렬화한다.

1. 첫 Commit 효과 전에 현재 capsule·완료 statement·exact actor/root 상태, 적용/종료 비용, 변경 table 목록과 publication slot·receipt 저장 공간을 모두 선예약·검산한다. 신규 CREATE table의 Reserved entry는 actual CREATE 예약에만 연결되고 Abort/Cancel은 이를 반환한다. Row는 기존 table entry를 요구한다. 선예약 실패는 새 Commit을 stage하지 않는다.
2. isolation mutex에서 관측 mask를 고정 복사하고 잠금을 놓는다. publication mutex에서 해당 **read/write table**의 identity와 `last_change_q ≤ transaction start_q`, 관측한 catalog namespace의 `catalog_q ≤ start_q`를 검사한다. 자체 미Commit 변경은 published epoch를 올리지 않으므로 외부 변경에 섞지 않는다. DB 전체 `Q == start_q` 검사는 금지한다. 검증 뒤 publication lock을 놓고 page/gate/WAL 작업을 수행한다.
3. Serializable 충돌은 reserved full abort 경로로 인계한다. 앞선 성공 statement까지 undo한 뒤에만 거래 종료 성공을 알린다. read-only Serializable은 쓰기/Commit WAL을 만들지 않고 직렬화된 validation 성공 뒤 slot/guard를 반환한다. 충돌 종료는 SerializationConflict이며 정상 Commit 성공이 아니다. ReadCommitted에는 이 table epoch 검증을 적용하지 않지만 실제 write set/publication 검산은 공통이다.
4. actual InstalledCommit의 원 requirement·key·digest·whole-install 증거와 준비한 변경 목록이 일치해야 공개할 수 있다. 원 publication lock 한 구간에서 영향을 받은 table epoch와 Q를 같은 installed q로 갱신한다. **Row Commit은 실제 남은 logical Row 변경의 table만**, CREATE Commit은 새 table entry와 catalog namespace를 갱신한다. rollback된 write bit는 검증에 보수적으로 남아도 실제 변경 publication 목록으로 쓰지 않는다. physical Prune/stamping/RootFree는 logical epoch를 전진시키지 않는다.
5. durable 뒤 새 table 등록/할당·fallible quota 획득·사용자 callback이 없다. 준비된 원 slot에만 bounded 설치한다. poison/receipt 불일치/부분 install은 원 UNKNOWN·fence·재시작 의무를 보존하며 ACK를 내지 않는다. 정상 whole install·epoch/Q publication·종료 소유 반환 뒤에만 ACK한다. publication 뒤 ledger borrow를 반환하므로 다음 Commit의 validation은 새 epoch를 본다.

### 신규 RowId의 논리 배타권

이번 Missing-only INSERT는 영속 비재사용 RowId, actual actor·RowReserve·RootJob의 봉인된 권한으로 RowUID의 X 소유를 표현한다. 새 lock-map/waiter slot을 만들지 않으며 raw RowId·다른 actor·이전 statement receipt로 같은 행을 바꿀 API를 제공하지 않는다. 성공 Forward와 Compensated root의 소유는 actor terminal까지 유지한다. statement rollback이 그 root를 조기 Free하거나 maintenance에 넘기지 않는다. Reserve→Cancel은 아직 사용자 Row가 생기지 않은 unused Job만 반환하고 해당 실행의 RowId high-water를 되돌리지 않는다. 재시작 뒤 비재사용 검산은 실제 선택된 complete/durable issued prefix가 보존한 high-water를 기준으로 한다. RAM slot에만 복사된 미동기 Reserve를 이미 영속된 발급으로 간주하지 않는다. ACK된 행의 발급은 원 Commit의 exact WAL prefix에 포함되어야 한다. 이 구분은 매 Reserve의 강제 sync를 새로 요구하거나 RAM-only fault cut을 durable 복구 증거로 바꾸지 않는다.

이 표현은 논리 배타권의 생략이 아니다. 기존-key 변경·권한 양도·index lock이 필요한 입력은 첫 효과 전 Unsupported로 거절하며 일반 wait-for/deadlock 공급을 제공했다고 하지 않는다. actual root/terminal queue 수와 metadata는 [자원표](dev3-resource-bounds.md#row-missing-module-budget)에 청구한다. terminal 이후의 회수도 snapshot/pin/horizon과 별도 RootJob 수명을 지킨다.

### 필수 반례와 채택 조건

선정 공급에는 같은 table absence→서로 다른 RowId INSERT의 두 Serializable 거래에서 두 번째 전체 abort, 서로 다른 table의 두 writer 성공, readonly transaction 종료 직전 관련 table/CREATE 변경 충돌, RC 같은 statement 안정·다음 statement 새q, 실패 statement 관측 집합 보존, CheckedTable 재사용과 stale origin/generation, status 설치→Q 공개 사이 reader, Row Commit이 catalog epoch를 올리지 않음, physical cleanup이 논리 epoch를 올리지 않음을 각각 포함한다. raw actor/RowId로 다른 actor의 CLR, compensated root의 terminal 전 free, durable 뒤 table slot 부족을 허용하는 mutant도 거절해야 한다. 정확 schedule·selector·독립 이력과 시간 한도는 [소비자 인수](dev3-module-consumers.md#acceptance)에 연결한다.

대안인 DB 전역 Q 비교는 독립 table도 충돌시켜 제외했다. table별 disk epoch 추가는 이전 open 거래가 남지 않는 첫 범위에서 필요하지 않으므로 채택하지 않는다. 별도 전역 lock manager를 선행으로 만드는 대신 원 control·publication의 bounded 장부를 확장한다. 기존 §5.1의 의미는 대체하지 않으며 **선정 scope의 공급 방식만 상세화**한다. 확장된 table 수·DROP/재사용·병렬 writer·기존-key 변경을 추가할 때 이 표현·slot 수·직렬화와 F05를 다시 검토한다. [최종 독립 D2 검토](../evidence/module-independence-survey-20261026.md#final-design-review)를 수신해 채택했으며 제품/source census·실제 시험은 미완료다.


원 공통 동시성 owner의 [C2 조회 수명 부분공급](../evidence/module-independence-survey-20261026.md#c2-read-operation-lifetime)은 `OwnerSlot`의 read-operation 표시와 기존 Commit Drain을 연결한다. 기존 Content 구간 사이의 조회도 원 슬롯에 남으며 같은 owner의 Apply를 거절한다. 원 reference cleanup 후 표시를 반환하고 Condvar를 깨우며, fence/poison·forgotten ownership을 성공 재사용으로 바꾸지 않는다. Pending 중 LOAD는 유지한다. 이는 byte credit·writer progress 몫·격리 read/write-set 구현을 대신하지 않는다.

<a id="review-adoption-20261104"></a>
## REVIEW-012 후속 — 현재 의미와 일반 writer·reader 설계 입력

[A0/A4](../plans/dev3-implementation-plan.md#review-adoption-20261104)는 현재 기본 Serializable·table/catalog 검증, RC observation mismatch의 전체 거래 abort, 최대 TxnId deadlock victim의 전체 rollback, own mutation 뒤 cursor 무효화, snapshot 강제 만료 금지를 유지한다. 이들은 현재 작업 기준이며 Oracle 대응 항목의 영구 거절이나 사용자 제품 방향 결정이 아니다. A0는 일정11 구현 전(앞선 leaf에 영향이 있으면 해당 동결 전) RC 기본·statement restart·세밀한 Serializable 검증·Oracle식 deadlock 처리의 대안·보장·비용을 제출한다. 반환한 결과·재실행 가능한 효과·lock ledger·rollback reserve·새 snapshot·write skew/phantom을 비교하며, 제품 방향/호환 약속/필수 보장 변경은 D3 사용자 결정, 위임 안의 내부 상세화는 D2로 구분한다. 이미 공급한 제한 UPDATE의 동작을 소급 변경하지 않는다.

일반 writer 설계는 다음 경계를 각각 기록한다. transaction capsule 수를 실제 병렬 writer 수로 보고하지 않는다.

| 현재 경계 | 설계·관측 의무 |
| --- | --- |
| `MutationPort`의 유일 ledger/workspace 대여 | validation→durable→설치→Q 공개의 실제 직렬 구간과 준비 병렬화 가능 구간을 표시. 여러 작업이 공존할 때 workspace·metadata·page/pin·rollback/WAL 합계 재계산 |
| Row preflight/Reserve/Forward의 `TerminalReadGate` | LOAD·전체 replay·durable 대기를 포함한 gate 수명과 전체 read-operation drain을 구분. Commit Pending 전에 gate를 여는 현재 예외도 보존. gate 축소 전 source loan·reader pin·old/new page 가시성·fence 수명 증명 |
| Root/Job/Status 공통 page | 모든 연산이 같은 page를 바꾼다고 가정하지 않고 opcode별 page 집합과 충돌을 기록. 분산 시 inventory·회수·복구·page 순서와 자원 상한을 함께 동결 |
| row/key 잠금 위치 | 현재 bounded 메모리 row/key lock 계약, row의 TxnRef/ITL 소유, 혼합형을 비교. 결정은 영향받는 row 형식 동결 및 일정11 구현 전. 아래 잠금 수명 반례·DEV7 비용을 제출 |
| WAL slot·의미 설치 장벽 | [3.04의 A3](dev3-task-04-wal.md#review-adoption-20261104)와3.11을 수신. Root 분산·group commit을 same-page 설치/flush 순서의 증명으로 대신하지 않음 |

row 안의 `TxnRef`는 우선 version creator/status 참조이므로 그 존재만으로 transaction X lock이 되지 않는다. 첫 변경 전 잠금, statement rollback으로 stamp를 복원해도 거래 종료까지 남겨야 하는 잠금, split/이동·DELETE·재사용, 미존재 UNIQUE key의 충돌을 각각 설명해야 한다. row 소유를 disk에 두더라도 key lock·waiter·wait-for graph·취소와 full rollback의 예약/메모리 상한은 남는다. [DEV7 D7-STORAGE](dev7-sql-extensions-design.md#storage-extension)의 최초 확장 목표(4,096 mutation·64MiB)는 무제한 거래 약속이 아니다. 각 대안에서 현재256/1MiB와 후속 확장 목표의 lock/write-set/Undo/WAL 비용, 재사용 가능한 경계와 바꿔야 할 형식/API를 제출한다. 이번에 상한을 해제하거나 VersionStamp를 잠금으로 재해석하지 않는다.

실제 동시 실행을 공급할 때 [D3-ADOPT-04](../plans/dev3-test-plan.md#review-adoption-20261104)에서 독립 table/행, 같은 page의 다른 slot, 실제 row/key 충돌, reader·ager·flush·취소를 구분한다. 직렬·미지원 범위도 명시한다. 현재 single-writer 경로의 안전성을 유지하는 일반 row 공급은 병렬 writer 전체 완료를 기다리지 않는다.

<a id="scope-002-isolation"></a>
## 격리와 긴 읽기 정책을 결정하기 전 비교할 이력

2026-12-12 · [구현 순서](../plans/scope-002-design-plan.md#sequence)의 A0·A4 검토 입력이다. **U2·U4는 사용자 결정 전이다.** 아래 비교는 §5의 기본 Serializable, RC 관측 불일치의 전체 거래 중단, 교착 희생자의 전체 롤백, 자기 변경 뒤 커서 무효화, 활성 스냅샷의 강제 만료 금지를 유지하는 상태에서 시작한다.

| 선택 | 두 후보를 구별할 최소 이력 | 판단 근거와 우선 검토안 |
| --- | --- | --- |
| U2 기본 격리 | 한 거래가 같은 범위를 두 번 읽는 사이 다른 거래가 행 하나를 넣고 커밋한다. | RC는 두 번째 문장에서 새 행을 볼 수 있다. Serializable은 처음 시점을 유지하고 검증 때 외부 변경을 판정한다. 기본값을 바꿀 때는 애플리케이션의 반복 읽기 보장과 전체 거래 재시도 빈도를 함께 제시한다. |
| U2 RC 쓰기 충돌 | 두 행 중 하나를 이미 바꾼 뒤 두 번째 행의 X 잠금을 기다렸다. 경쟁 거래가 조건 열을 바꿨다. 내용이 같아진 새 버전도 별도로 비교한다. | 전체 중단과 **문장 전체 재시작**을 먼저 비교한다. 재시작은 해당 문장의 변경을 되돌린 뒤 새 시점에서 조건·대상·키를 모두 다시 계산한다. 한 행 재평가는 조인·집계·여러 행의 제약을 어느 시점에서 해석할지 추가 정의가 필요하다. |
| U2 Serializable 검증 | 두 거래가 같은 두 행을 읽고 각자 다른 행을 바꿔 함께 지켜야 하는 조건을 깨뜨린다. 빈 범위의 동시 삽입도 비교한다. | 현재 테이블 단위의 불필요한 충돌 수를 먼저 잰다. 세분화 시 읽은 행뿐 아니라 빈 결과·범위·카탈로그 변경을 포착하고 분할 뒤 검증할 수 있어야 한다. 쓰기끼리의 충돌만 검사하면 두 거래가 모두 성공할 수 있다. |
| U2 교착·커서 | 앞 문장의 잠금으로 순환 대기가 남거나, 커서가 이미 일부 결과를 보낸 뒤 같은 거래가 행을 바꾼다. | 가장 큰 TxnId의 거래 전체를 되돌리는 현재 방식과 문장만 취소하는 안을 비교한다. 후자는 보유 잠금을 유지한 뒤에도 순환이 풀리는지 설명해야 한다. 커서 유지안에는 자기 변경 가시성·중복 반환·재개 위치의 별도 규칙이 필요하다. |
| U4 긴 읽기 | [공통 이력](../plans/scope-002-design-plan.md#history)의 R을 유지하면서 보존 공간을 소진한다. 대기 서버와 백업도 같은 로그를 요구하는 경우를 더한다. | 디스크 증설과 명시적 조회 실패를 비교한다. 증설에는 속도·최대량과 한도 도달 시 동작이 필요하다. 조회 종료안은 대상 선정·오류·재시도, 진행 중인 읽기와 핀 해제 확인 뒤 회수 시점까지 정한다. 어느 쪽도 활성 롤백·복제·백업에 필요한 자료를 먼저 버릴 수 없다. |

**우선 비교할 조합.** U2에서는 RC 기본과 명시적 Serializable을 제공하는 경우의 재시도 비용과 보장을 현행 기본값과 대조한다. U4에서는 설정 한도까지 보존 공간을 늘리고 이후 해당 장기 조회를 명시적으로 종료하는 안을 먼저 검토한다. 부분 결과를 받았다면 미완료를 알리고, 거래 시점을 잃은 Serializable 거래가 어떻게 종료될지 정한다. 준비된 분산 거래의 보존 의무도 분리한다.

**재시작 후보의 제한.** 이미 외부에 결과를 보냈거나 재실행할 수 없는 효과가 있으면 자동 재시작하지 않는다. 앞 문장과 그 잠금, 이미 쓴 WAL·보상 로그, 전체 취소 예약이 남는 상태에서 새 시도를 감당할 수 있어야 한다. 횟수·시간이 소진되거나 취소·교착·커밋 시도와 겹칠 때 호출자에게 반환할 오류와 거래 상태를 먼저 정의한다. [대상 목록](dev4-sql-design.md#scope-002-dml)은 이전 시도와 섞지 않는다.

**A4 잠금 위치는 내부 설계다.** 현재 메모리 목록은 작은 구성의 비교 기준이다. 행 내부 소유 정보만으로는 첫 변경 전과 아직 없는 키의 잠금을 나타낼 수 없다. 디스크에 거래별 보유 내역을 두고 경합 중인 소유자·대기 관계를 메모리에 유지하는 안을 우선 비교한다. 다음 세 항목을 함께 설명할 때 후보를 선택한다.

1. 미상주 키 조회 중 경쟁자가 같은 키를 잠가도 둘 다 소유자가 될 수 없다. 페이지·조회표의 짧은 잠금을 놓고 I/O를 한 뒤에는 세대와 소유를 재확인한다. 대기 취소와 소유 해제의 순서를 정의한다.
2. 문장 취소로 행을 원복한 다음에도 잠금이 유지된다. 분할·이동·삭제·재사용은 다른 행으로 잠금을 옮기지 않는다. 재시작 시에는 미완료 거래를 정리하거나 충돌 보호를 재구성한 뒤 접근시킨다.
3. [자원 합산](dev3-resource-bounds.md#scope-002-capacity)으로 행 수에 비례하는 메모리 한도가 남지 않는지 확인한다. 독립 행의 대기와 같은 페이지의 짧은 경합을 나누고, 병렬 실행 뒤에도 [커밋 설치 순서](dev3-task-04-wal.md#review-adoption-20261104)를 지킨다.
