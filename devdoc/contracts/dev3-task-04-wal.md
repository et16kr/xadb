# DEV3 3.04 — WAL 변경 경로 개발 상세 명세와 설계도

2026-10-22 · **작업 상세 설계 / genesis·일부 producer 연결 / 일반 opcode·CLR·commit 미완료**

[공통 규칙](dev3-task-designs.md) · [WAL I/O](dev3-wal-io.md) · [frame](dev3-wal-format.md) · [의미 그룹](dev3-obligation-format.md) · [공통 변경 순서](disk-storage-design.md#mutation-protocol)

## 1. 목적·선행·책임

하나의 ordered WAL에 여러 거래/system owner의 완결 그룹을 순서대로 stage하고 authoritative page/descriptor 상태와 연결한다. 3.01의 관련 표현, existing genesis/fence, 3.10.1의 변경 guard를 수신한다. CLR의 논리 생산은 3.09, commit certainty와 공개는 3.11, epoch rotation/recovery continuation은 3.12가 소유한다.

현재 GenesisWalSession은 fresh epoch의 물리 write/sync만 제공한다. physical prefix를 semantic apply/flush/ACK 권한으로 바꾸지 않는다. RollbackStart producer와 allocation 전용 stage의 제한 구현을 범용 dispatcher 완료로 표시하지 않는다.

## 2. 요구와 API 계약

| 요구 ID | 명세 |
| --- | --- |
| 3.04-R1 | LSN은 DB 전체 epoch 사이에도 증가하는 논리 위치이며 file offset/q와 다르다. 실제 신뢰 predecessor·offset을 검산하고 wrap/재사용을 거절 |
| 3.04-R2 | caller 준비 bytes는 전체 envelope와 opcode 의미를 검산한 전용 prepared 값만 stage에 전달. raw legacy 경로가 미지원 semantic tag를 승인하지 않음 |
| 3.04-R3 | 완결 그룹에는 effect·head/edge/count·progress·remaining obligation·ownership delta를 해당 opcode대로 결합. owner predecessor/hash·generation·그룹 누계를 검산 |
| 3.04-R4 | update/CLR/system 변경은 고정 slot에 bounded copy한 뒤 authoritative page/descriptor/recLSN 등록을 같은 변경 구간에서 마침. Commit의 Committed status·terminal 공개 설치는 sync 뒤 3.11의 별도 경계에서 수행. append 뒤 허용된 적용의 부분 실패는 Fenced |
| 3.04-R5 | I/O claim이 pending bytes를 독점한 뒤 gate를 놓고 write_all_at/sync. 완료 전 slot overwrite·중복 sync·동일 불명 frame 재전송 금지 |
| 3.04-R6 | 성공 sync는 실제 완결 LSN/offset prefix만 전진. 실패/unwind/poison에서는 원래 effect/cause를 보존하며 synced로 추측하지 않음 |
| 3.04-R7 | Commit stage부터 sync 뒤 status/terminal·descriptor·dirty/DPT 설치 완료까지 전역 의미 설치 장벽 유지. 물리 slot Idle만으로 후속 page-effect 그룹 stage/apply를 허용하지 않음 |

| 연산 경계 | 입력 | 출력·수명 |
| --- | --- | --- |
| prepare semantic | before snapshot, expected owner chain, 예약, target pages | caller workspace의 immutable prepared group; authority 아님 |
| stage/apply | consuming prepared+guard+authoritative frame 집합 | update/CLR/system의 완결 그룹과 적용 등록 완료; first recLSN·owner chain 전진. Commit은 준비 상태를 보존하고 공개 가능한 status 설치를 sync 뒤로 넘김 |
| sync through | 실제 소유한 staged prefix | 확인된 durable prefix 또는 fence; 임의 숫자 LSN만으로 flush 권한 생성 불가 |
| prefix 관측 | 건강한 session | stream/file·complete/synced LSN/offset; 거래 결과와 구분 |

## 3. 두 경계의 설계도

아래 sequence는 update/CLR/system page 변경 경로다. Commit은 같은 frame 검산·stage·physical sync를 소비하지만 **Committed status·terminal 공개 설치를 stage 직후 수행하지 않는다**. 준비한 Commit 의미와 자원 소유를 유지한 채 durable prefix를 확인하고, [3.11의 sync→status→frontier 순서](dev3-task-11-commit.md)로 지연 설치한다. generic dispatcher가 Commit을 일반 update처럼 적용하지 못하도록 F02에서 별도 권한·진행 상태를 동결한다.

```mermaid
sequenceDiagram
  participant O as 변경 owner
  participant G as version gate와 page latch
  participant W as WAL slot
  participant F as 파일 port
  O->>O: 자원과 전체 pin, frame bytes 준비
  O->>G: 정해진 rank로 획득, before 재검사
  G->>W: Idle와 동일 predecessor 확인, complete stage
  G->>G: page와 descriptor, ATT/DPT, recLSN 적용
  G-->>O: 모든 latch와 gate 해제
  O->>W: I/O claim, pending 소유 인계
  W->>F: gate 밖 write_all_at와 sync
  F-->>W: 실제 결과
  W-->>O: synced prefix 또는 Fenced
```

slot의 물리 상태는 `Idle → Complete → IoOwned → Idle`, 오류/poison은 `Fenced`다. Complete가 되었다고 해당 거래가 commit된 것은 아니다. semantic 적용 중 실패하면 page 일부를 계속 사용하거나 뒤 그룹을 stage하지 않는다.

이 물리 상태와 [의미 설치 장벽](disk-storage-design.md#commit-installation-order)은 별개다. 일반 update/CLR/system은 stage 구간에서 설치를 마치지만 Commit은 sync 뒤 설치까지 같은 의미 소유를 유지한다. `Idle && 의미 설치 완료`를 모두 확인해야 다음 page-effect 그룹을 stage할 수 있다. T1 Commit@c가 아직 status page P에 없는데 T2가 P의 다른 status slot을 @c+1로 설치·flush하는 순서는 금지한다. 장벽은 준비/읽기/이전 image의 flush를 막는 I/O mutex가 아니며, Commit의 선예약 continuation만 미설치 효과를 완료한다. 대기 producer는 turn·pin·공유 workspace와 적용 lock을 반환하여 continuation을 막지 않는다. 설치 실패/fence 뒤 Idle로 돌아왔다는 이유로 append를 재개하지 않는다.

prepare snapshot과 실제 stage 사이에 다른 producer가 진행할 수 있으므로 재검사한다. Busy이면 slot bytes를 덮지 않는다. 같은 LSN이라도 offset/owner before SHA가 달라진 요청은 stale다. input frame에서 expected predecessor를 가져오지 않는다. stage/apply 성공 뒤 I/O 대기를 위해 page/tree/version/append lock을 유지하지 않는다.

## 4. 프레임·예약·오류 처리

frame 상한1MiB와 header/trailer192, PageRedo header64·INIT page16KiB, semantic envelope/descriptor/native/edge/inventory의 실제 크기를 합한다. 논리 payload1MiB를 physical WAL/CLR 상한으로 복사하지 않는다. 한 frame에 못 들어가는 작업은 **각 중간 상태가 자체 복구 가능하도록** 그룹을 나누고 obligation을 인계한다.

WAL slot1MiB와 component64KiB는 metadata8MiB 안의 기존 배정이다. caller prepared buffer는 private 또는 maintenance에서 따로 센다. physical attempt 구간은 `미시도 예약 → attempted/uncertain charge → 확인된 prefix`로 한 번만 이동한다. 이미 쓴 bytes는 owner의 remaining 감소와 관계없이 회수 전까지 retained다.

| 실패 | 판정 |
| --- | --- |
| 준비 중 입력/범위/용량 오류 | healthy authority 불변; 예약 반환 범위 명시 |
| stage 재검사 실패 | 새 group 미적용, caller 상태에 따른 재준비; 기존 fence/poison은 축소하지 않음 |
| stage 뒤 apply 불완전 | 공통 fence, slot/예약/dirty 소유 보존, recovery 요구 |
| short/Interrupted | port 규약으로 남은 bytes 진행; zero/invalid count·오류는 fence |
| sync 뒤 prefix 공개 실패 | durable 가능성을 취소하지 않음; fence·상위 certainty 판정으로 인계 |

## 5. 구현 단위·인수

3.04.1은 typed stage/apply·authoritative 소유와 stage 직후 unwind 경계를 닫는다. 3.04.2는 일반 interleaved append/sync·owner chain을 닫는다. 각 row/index/catalog/SMO/CLR/terminal producer는 소비 leaf가 추가하고 동일 소비 경로의 의미·fault를 함께 검증한다. terminal producer마다 허용된 설치 장벽을 따르며 특히 Commit은 sync 전 공개 가능한 Committed 상태로 전이하지 않는다.

독립 입력은 정상 interleaving, wrong predecessor/hash·owner generation·중복/누락 그룹, hash를 다시 맞춘 native/redo 불일치, stale snapshot/Busy, apply 전후 unwind, 각 write/sync before/partial/after, durable 후 공개 실패다. 외부 관측으로 complete와 synced prefix를 구분한다. DS02/05·KU10·RC-T12/14의 해당 변경 경로에 연결하고 무변경 genesis/codec 시험은 반복하지 않는다.

## 6. 착수 전 동결·완료 조건

의미 설치 장벽의 opaque owner·물리 Idle과의 조합, Commit continuation의 자체 admission, 대기자의 turn/공유 workspace 반환·양도, 취소 시 pending bytes와 첫 byte certainty, 오류 뒤 fence를 F02/F05에 포함한다. 후속 그룹의 설치 순서와 공유 status page 반례는 [3.11-T11](dev3-task-11-commit.md#installation-barrier)의 계약과 함께 인수한다.

일반 opcode별 native effect와 descriptor transition, API의 정확 오류 우선순위·guard 수명, owner inventory 인계, frame 분할 중간 상태와 F05를 구현 전에 동결한다. 현재 [wal_io.rs](../../crates/engine/src/storage/wal_io.rs), [semantic_group.rs](../../crates/engine/src/storage/semantic_group.rs), [obligation.rs](../../crates/engine/src/storage/obligation.rs)의 실제 지원 범위를 기준으로 확장한다. append/sync 공급 완료는 commit/rollback/recovery의 상위 인수를 대신하지 않는다.

<a id="review-adoption-20261104"></a>
## REVIEW-012 후속 — live authority·redo·durability의 별도 설계

[A1–A3](../plans/dev3-implementation-plan.md#review-adoption-20261104)의 착수 입력이다. 현재 `history::replay_durable`의 prefix hash→재생→prefix hash, `history::row`의 native 의미 해석, 단일 물리 slot·그룹별 durable 대기를 기준으로 한다. 아래는 대안 선택의 의무이며 현 API·형식·검사 삭제나 새 cache의 채택이 아니다.

| 설계 단위 | 반드시 결정할 상태·반례 | 완료 조건 |
| --- | --- | --- |
| A1 증분 live 검증 | 검증 상태의 원 owner와 DB/timeline/open·epoch/base·LSN/offset·generation 결속. complete/staged와 durable 상태를 구분하고 거절·취소·부분 I/O·UNKNOWN·fence·writer 교체·reopen·REBASE/truncation·외부 source 변경 때 무효화/재구성/거절을 각각 정의 | 현재 전 opcode와 terminal·CLR·회수를 포함한 전이표, state/page/ledger 대조 범위, 기존 prefix를 다시 읽지 않아도 되는 신뢰 근거와 손상 검출 책임, F05 수치. 검증되지 않은 상태로 권한을 발급할 수 없음 |
| A2 redo 표현 | 현재 한 frame/page당 한 연속 patch와 다중 구간·연산형 대안. native before/after가 제공하는 effect/RowId/C′/projection을 어디서 복구하는지 대응 | canonical 순서·중복/겹침 거절·pageLSN·원자 적용·부분 실패·scratch와 frame 상한, independent replay 및 current-build 복구 입력 동결. 진단이라고 부르며 필수 의미를 삭제하지 않음 |
| A3 stage/sync 분리 | Begin/Reserve/Forward/CLR/정리/Commit별 durable 요구와 실패 certainty. 현 단일 slot 대 bounded queue/batch, sync 전 dirty page flush, Commit@c 미설치 뒤 같은 Status page@c+1 flush 반례 | complete/synced/installed/published frontier·WAL-before-data·Commit 설치·batch prefix 검증·Q 공개·checkpoint의 같은-cut·취소/UNKNOWN·bounded 대기와 종료 예약을 하나의 상태도로 증명 |

A1은 기존 전체 재생 유지·base 전환·증분 owner를 비교한다. touched-page 검증만으로 과거 prefix의 불변성이 입증된다고 가정하지 않는다. 독립 audit·복구의 전체 재구성 책임을 live 최적화와 분리하고, 기존 검출 범위를 바꿔야 하는 경우 그 범위·복구 가능성·운영 전제를 명시적으로 검토한다. 고정 snapshot에서의 projection·ledger·page 결과는 독립 이력과 대조한다. 반례가 남으면 현재 검증을 유지하되 아래 비용 목표를 충족한 개선 완료로 처리하지 않는다.

<a id="a1-cost-target"></a>
### A1 비용 목표와 미달 처리

초기 open/복구의 재구성 뒤, 같은 live 상태·동일 연산/변경량·동일 동시부하에서 **매 연산의 검증이 과거 전체 WAL 길이 E에 비례하는 hash/replay를 수행하지 않는 것**을 목표로 한다. 연산의 실제 변경량·새 durable 구간에 비례한 일은 구별한다. 전체 replay 유지는 비교 기준선이며 그 자체로 목표 달성이 아니다. base/checkpoint 전환을 택하면 전환 빈도·상각 비용과 foreground+정리+유지보수의 누적 read/hash/frame 비용을 함께 제시하여 전체 재생을 다른 경로로 옮긴 것을 개선으로 세지 않는다. open/복구·손상 의심 시 재검증의 범위와 비용도 따로 명시한다. 이 목표는 TPS나 절대 지연의 실측 합격 기준을 대신하지 않는다.

안전성과 이 목표를 동시에 만족하는 후보가 없으면 A1은 목표 미달·미완료다. 현재 구현은 보호를 유지하며, 담당은 실패한 반례·재설계안·제한 운영안·일정 영향을 제시한다. 목표 완화나 제품 범위/보장 변경이 필요한 안은 사용자 결정에 올리고, 기존 목표 안의 재설계는 D2로 이어간다. 현재 방식을 유지한 이유만 기록해 A1을 완료하거나 제한 profile을 일반 규모에 인수하지 않는다.

각 후보의 전이·native fault·계수 비교는 [D3-ADOPT-01–03](../plans/dev3-test-plan.md#review-adoption-20261104)으로 공급한다. 새 구현을 검증할 입력을 먼저 정하고, 기존 M0 API read/hash byte를 장치 I/O·TPS 또는 새 실행의 결과로 옮겨 쓰지 않는다. A1은 먼저 상세 설계하며 A2/A3 전체 구현을 선행 조건으로 두지 않는다.

<a id="scope-002-live"></a>
## A1 상세 설계 입력 — 검증한 WAL 구간을 언제 다시 사용할 수 있는가

2026-12-12 · [SCOPE-002 후속 순서](../plans/scope-002-design-plan.md#sequence) · **후보 비교와 반례. 구현안 선택·신뢰 범위 변경·시험 실행은 미완료다.**

현재 [history.rs](../../crates/engine/src/storage/wal_io/plan4_retention/history.rs)의 세 호출은 같은 재생기를 써도 확인하는 시점이 다르다. `validate_live`는 현재 descriptor·Job과 해당 profile의 예약 목록을 대조한다. `replay_lookup_cut`은 읽기용으로 설치된 과거 시점을 복원한다. `prove_capture`는 flush 후보와 원본 이력을 대조한다. 현재 장부의 검사 결과를 그대로 과거 읽기나 flush에 쓰면 미설치 Commit이 섞일 수 있다.

| 후보 | 줄일 수 있는 일 | 선택 전에 확인할 대가 |
| --- | --- | --- |
| 매번 전체 재생 | 현재 검출 범위와 비용의 비교 기준 | 고정 변경량에서도 과거 구간을 다시 읽으므로 [비용 목표](#a1-cost-target)에 미달 |
| 검증된 기준 복구본을 자주 교체 | 정상 경로가 다시 읽는 WAL 길이 | 교체 시 재구성·동기화 비용, 이전 세대와 새 세대의 동시 공간, 교체 중 독자와 실패 시 이전 세대 유지 |
| 원 소유자가 검증 상태를 보존하고 새 구간만 반영 | 정상 상태에서 이전 구간의 반복 해시와 재생 | 보존한 상태의 신뢰 근거, 변경 이력별 메모리 상한, 과거 읽기·flush에 필요한 시점의 보존과 무효화 |

증분안을 먼저 검토한다. 검증 상태는 원 저장 세션이 소유하며 DB·timeline·open, writer epoch, profile과 기준 복구본의 세대·digest, 파일 identity, 마지막 검증 LSN·끝 offset과 owner별 predecessor에 결합한다. 호출자가 건넨 LSN 또는 캐시 적중만으로 권한을 발급하지 않는다. 아래 표의 각 행에 실제 함수, 쓰는 상태, 원 소유자, 실패 후 재진입 위치와 동시 최대 자원(F05)을 대응해야 후속 D2에서 선택할 수 있다.

| 사건 | 허용할 전진과 실패 시 처리 |
| --- | --- |
| 최초 열기·재시작 | 선택한 기준 복구본과 채택한 WAL을 독립적으로 재구성한다. 이전 open의 증명은 재사용하지 않는다. 정상 쓰기는 기존 READY 조건을 따른다. |
| 준비·거절·취소 | 변경할 페이지의 identity·incarnation·이전 LSN과 내용, 장부·예약의 이전 값을 재검사한다. stage 전 거절은 검증 끝을 옮기지 않는다. 이미 기록한 Reserve의 취소는 별도 Cancel 그룹으로 검증한다. |
| 완결 stage·설치·sync | 추가 그룹의 순서·의미·예약 증감을 한 번 반영한다. update·CLR·시스템 그룹의 RAM 설치와 실제 sync 완료를 따로 기록한다. Commit은 sync 뒤 상태 설치, 그 뒤 공개 순번 q의 전진을 확인한다. 부분 설치나 I/O 결과 불명은 기존 fence·예약·확정성 규칙을 적용한다. |
| 과거 시점 읽기·flush | 요청 시점과 동일한 근거를 확보하고 그 이후의 변경과 분리한다. 보존한 근거가 없을 때의 재구성 비용도 센다. WAL보다 앞선 home 쓰기와 미설치 Commit의 추월은 금지한다. |
| 정상 REBASE·로그 회수·writer 교체 | 선택된 새 기준과 인계 범위를 검증한 뒤 새 세대에서 시작한다. 이전 세대를 요구하는 독자·복구 소유가 끝나기 전에는 해당 원본을 회수하지 않는다. 불명 선택은 양쪽을 보존하고 쓰기를 차단한다. |
| 예상 밖 절단·외부 변경·손상 | 의심되는 상태의 재사용을 중단한다. 원인을 보존하고 기존 손상·복구 규칙을 적용한다. 같은 파일 길이·세대라도 이미 검증한 중간 바이트의 변경은 놓칠 수 있다. 이전 digest만으로 현재 디스크 내용이 같다고 증명할 수 없다. |

**판정 반례.** 동일 길이의 이전 WAL을 바꾸고 새 그룹의 checksum만 맞춘 경우, Commit 동기화 뒤 상태 설치 전에 과거 읽기와 같은 페이지의 flush가 겹친 경우, CLR 재생 뒤 기준 복구본 교체 도중 다시 중단된 경우를 구분한다. 그룹별 페이지·참조·예약·공개 q와 외부 응답을 독립 이력으로 비교한다. 손상을 기존 시점에 검출할 수 없으면 검출 주체와 지연, 그 사이의 읽기·쓰기 영향을 명시하고 보장 변경 결정 전까지 기존 검사를 유지한다.

**비용 판정.** [M0 원자료와 한계](../evidence/f6-wal-revalidation-survey-20261102.md#f6a-m0)는 메모리 어댑터의 한 행 INSERT와 정리에서 시작 WAL 길이 E에 대해 `30 × E + 8,691,603`바이트를 읽은 기록이다. 후속 비교에서는 같은 논리 상태·변경량에서 E만 바꾸고 위 세 호출별로 과거 구간과 새 구간의 읽기·해시 바이트, 재생 그룹 수를 나눈다. 기준 교체·정리·복구는 각각 비용과 발생 횟수를 남긴다. 장치 I/O, 대기 시간, 처리량은 별도 실측 대상이다.
