# XADB PR #73 최신 main 반영 후 Catalog native 실행 결과 독립 검토

2026-12-12 KST · 검토자 `/root/cat_native_review` · **ACCEPT** · 필수 지적 0건

실행 입력은 `42b3562e79f188bee30a079385739eaa84e2bb2c`이다. 독립 검토에서 시험을 실행하지 않고 이 입력의 실행 증거를 검산했다. 기존 입력의 이력과 별도로 판정했다.

| 사례 | 단계별 LSN | 검산한 결과 | 초 |
| --- | --- | --- | ---: |
| N01 | 9 → 19 → 25 | ACK T와 ACK U 절단 후 T, 재진입 후 T와 U를 조회했다. | 6.888 |
| N02 | 8 → 10 → 16 | DWB에 Catalog image가 있고 home 쓰기 전인 지점과 CLR durable 지점에서 절단했다. 재진입 뒤 T가 보이지 않았다. | 4.652 |
| N03 | 9 → 15 | 성공한 WAL sync 뒤 결과 불명에 ACK는 없었다. 복구 후 T를 조회했다. | 3.737 |

- 사전 검토와 admission의 모든 증거 hash, 계획, 원본 7,489개의 SHA-256, controller와 ELF를 대조했다. 세 controller 로그는 각각 result와 일치한다. 단계별 planned·reaped·identity, 효과 로그와 출력에서 독립 PID 8개가 동일 ELF의 단일 selector를 실행한 것을 확인했다. 예정한 절단 5건은 마지막 barrier와 SIGKILL이 일치했다. 정상 종료 3건은 각각 한 건 통과와 열린 handle 0개를 기록했다.
- 8개 snapshot에서 WAL 56개 frame을 고정 oracle과 바이트 단위로 대조했다. 재개 5건은 CURRENT 및 선택한 Base4의 digest·capture, 각 arena 64개 page와 직전 WAL 삭제 전후의 디렉터리 동기화 순서를 검산했다. 정상 종료 3건의 할당된 home page를 oracle과 대조하고 최종 database와 마지막 snapshot이 일치함을 확인했다.
- 사례별 실행 1회, 각 30초 이내다. file peak 3개, fd peak 6개와 snapshot·DB·총 산출물 한도 안에 들었다. 종료 시 최소 여유 공간은 153,464,344,576바이트다. 복구 후 Full 조회 결과로 한정한다. 퇴거 후 재적재는 CEV 사례의 범위이고 Row overflow payload는 이 시험의 입력에 없다.

| 항목 | SHA-256 |
| --- | --- |
| input_identity | `56e3a52b347c269c5289b0a483bb79329b8f2fe8d2b3811a9963395ae17fd4c5` |
| binary_sha256 | `ae865ad5f1b55a8591badb373bfc629092f1b6f7589e27e0d0dbd5c9c2a18a91` |
| source_fingerprint | `a6df916288594539d8421667e153b87262c222766dc3bc00702183d44eded559` |
| controller_sha256 | `f697828781df43bafa7bcf4ea47e19b83946b89ce53017ac04f98c99cf664160` |
| input_sha256 | `f6e0dd554a91931cc8e048e775a666dacd777f0c1c3285abed6773ec15f21eeb` |
| admission.json | `eb28b8446ad2f2e3d3eab82923ebc8488b57c63b61012aadfdc7b1f20f92f74d` |
| catalog-native/N01/result.json | `cedb9ef368e627567af882f613efa4cf9aa59982bdd1e833fcbbdbc99b52d2a9` |
| catalog-native/N02/result.json | `8fef97516b86cfb98653345e3eb223ddb019cc3813430e959b013fcacc051ead` |
| catalog-native/N03/result.json | `bcee23b6efad7e9836d35318a395ff3b45a14be437ff42ea7d004fa2fc055afb` |
| N01-controller.log | `0fe9364891a45e0d0cad7dd1e003e29dbcd51091cf3b989aa2d52cb214f42d6d` |
| N02-controller.log | `dd5718014a2ff1aa0db2a413071ca7ed648e78714a0af389d7af9ff7f10af387` |
| N03-controller.log | `ce8a9f47ded3c2c2a31f27997ba30dd951ad77d51f8e9c11f6fadace68c1e844` |
