# XADB PR #73 Catalog native 실행 후 독립 검토

2026-12-12 KST · 검토자 `/root/cat_native_review` · **ACCEPT** · 필수 지적 0건

`cebaef5fbc8d65932cdba56ef20de9f779a70aac`의 입력 `ce90b190c631d8a8e48b49dbec64c7358dd6aacb6aed2dd4f5f9d8573fefb7fb`에 대해 기존 실행 결과를 읽고 검산했다. 시험을 재실행하지 않았다. 독립 입장 기록, 계획과 admission의 증거 hash, 원본 7,487개 파일의 SHA-256, controller와 ELF, 세 controller log와 result의 일치, 단계별 planned·identity·reaped·effects·stdout 및 snapshot을 확인했다. ELF SHA-256은 `4fca6d0ab86107e6176fa0d13083637b656c14712427df9ee9547035c8dddff9`다.

| 사례 | 관측한 LSN과 결과 | 초 |
| --- | --- | ---: |
| N01 | 9와 19에서 T·U ACK를 각각 관찰한 뒤 중단했다. 복구 중 T가 보였고 25에서 T와 U 모두 보였다. | 6.336 |
| N02 | 8에서 Catalog page 8이 DWB에 있고 home에는 반영되기 전에 중단했다. 10에서 CLR durable 절단 후 16에서 재진입해 T가 없음을 확인했다. | 4.582 |
| N03 | 9에서 WAL sync 성공 뒤 오류가 발생했고 ACK 없이 UNKNOWN이 관측됐다. 15에서 T가 보였다. | 3.660 |

각 사례 1회, 8개 PID가 각각 예정된 단일 worker를 실행했다. 절단 5건은 마지막 barrier·marker와 외부 SIGKILL이 맞고 정상 종료 3건은 각각 시험 1건 성공과 열린 handle 0개를 기록했다. file peak 3개·fd peak 6개 이내이고 각 사례 30초 이내였다. 종료 시 최소 여유 공간은 153,828,548,608바이트다.

독립 검산에서 8개 snapshot의 해당 epoch WAL 56개 frame을 고정 oracle과 바이트 단위로 대조했다. 다섯 번의 재개에서 CURRENT·선택 Base4 digest와 capture, 각 64개 arena page, 이전 WAL 삭제 전후의 디렉터리 동기화 순서를 확인했다. 세 최종 snapshot에서 할당된 home page를 oracle과 대조했고 마지막 database가 최종 snapshot과 일치했다.

복구 후 Full 조회의 관측이다. 퇴거 후 재적재·보호 집합의 직접 검증은 원 CEV 사례에 속한다. 다른 head의 입력이나 DEV3 전체 인수로 확대하지 않는다.

| 원본 파일 | SHA-256 |
| --- | --- |
| admission.json | `e2e5bf3b054690ab277cfcbd07f0ec2baa93ea481ad68a9ee0c868752296f9b1` |
| catalog-native/N01/result.json | `12757380b6ef70d3bb80bf3c0f42ec8f4798efb9b3ba28ef731787fda34caf8d` |
| catalog-native/N02/result.json | `1abdd7d0c4602532640952792c48fb08cc98709ad689b9de2979dcf126291699` |
| catalog-native/N03/result.json | `78ea09ea1d5ccacd4ea896eebd9adafd377715e906a0b04604848e782f996daf` |
| N01-controller.log | `eb9255d15ee49d2ca37bda04392928c0c40d9ad25ab3f95ec2f21238e62ded8b` |
| N02-controller.log | `22cc80434e3afa57f908731525f7aac16aade130cc39b185ed4d79e99071390b` |
| N03-controller.log | `6b2e19a3855ea70ffff1a6676279153afbc6445e166853b65428e3ecc8e18c04` |
