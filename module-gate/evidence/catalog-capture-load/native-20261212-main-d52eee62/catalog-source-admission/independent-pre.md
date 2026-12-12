# XADB PR #73 최신 main 반영 후 Catalog native 실행 전 독립 검토

2026-12-12 KST · 검토자 `/root/cat_native_review` · **ACCEPT** · 필수 지적 0건

`de04ab53`에 `d52eee62`를 병합한 `42b3562e79f188bee30a079385739eaa84e2bb2c`의 tree는 `bc5eb925b3083380ef1a92d302d03630e7b85912`다. 사용자가 승인한 이 입력의 N01·N02·N03 각 1회에 한한다. 첫 실패에 중단한다. 이전 입력의 증거는 원래 범위에 보존한다.

- main과 대조한 Catalog 변경은 Full `lookup_catalog`가 `select`에서 `capture_catalog` 전에 `load_catalog`를 부르는 경로다. 기존 독립 D2 대상 24개 blob은 동일하다. 새 binary에는 O2b·O2c 변경이 포함된다. 시험은 복구 후 `prepare_catalog`를 거쳐 Full 조회를 한다. Row의 overflow 분기나 퇴거 후 재적재의 직접 검증으로 확대하지 않는다.
- N01은 두 ACK 뒤 재시작해 T와 U의 존재를 확인한다. N02는 home 반영 전과 CLR durable 뒤 절단하고 재진입해 T의 부재를 확인한다. N03은 sync 성공 뒤 결과 불명에 대한 ACK 부재와 T의 복구를 확인한다. 계획의 원 selector·단계·절단·예산이 controller와 일치한다. 30초 한도(작업 29초와 감사 1초), file 3개, fd 6개, DB 32 MiB, snapshot 128 MiB, 산출물 및 주소 공간 각각 1 GiB를 유지한다. 검토 시 가용 공간은 약 143 GiB였다. 각 단계 60 GiB와 추가 예약분 검사를 유지한다.
- Git 입력 7,489개 전부의 경로·모드·blob과 두 manifest의 길이 및 SHA-256을 대조했다. Oracle manifest와 raw 221개 5,794,810바이트의 길이와 hash를 확인했다. Cargo build-finished 성공, 유일한 test ELF와 지정 binary의 inode, 정적 결과의 입력·source·ELF를 대조했다. 실행 전 검토 중 시험을 실행하지 않았다.

| 항목 | SHA-256 |
| --- | --- |
| gate input | `56e3a52b347c269c5289b0a483bb79329b8f2fe8d2b3811a9963395ae17fd4c5` |
| plan.json | `a712fe6e032f2b659870145ac6d9cce7f54467c99ac1ed90233c8c4fc9e0f43c` |
| source-files.json | `004d36c50a4e1ff821a80bf2ae509018a552ec2d67248e2dc782e44ae1433a1a` |
| catalog-source-admission/source-sha256.json | `a6df916288594539d8421667e153b87262c222766dc3bc00702183d44eded559` |
| catalog-source-admission/toolchain.log | `de208b31b8a4ed666d4c475f04f879ff1b2528542472abd0bb176f6b81a931e3` |
| catalog-source-admission/build.log | `1182c55b7162ca304c1e1313b56049114daded6690feb1cab4f4784bc0d006a4` |
| catalog-source-admission/build.jsonl | `738a1ada167c7ca612b484720efcb76b1888558caa2299381ac8f61a9c056e24` |
| catalog-source-admission/result.json | `b0aef16514ff09835a9d7f67ca12280a9ca5a79f2556fee814d639d70e4e8073` |
| xadb-engine-tests | `ae865ad5f1b55a8591badb373bfc629092f1b6f7589e27e0d0dbd5c9c2a18a91` |
| source/scripts/dev3_catalog_native.py | `f697828781df43bafa7bcf4ea47e19b83946b89ce53017ac04f98c99cf664160` |
| source/tests/fixtures/dev3-catalog-create/native3/input-plan.json | `f6e0dd554a91931cc8e048e775a666dacd777f0c1c3285abed6773ec15f21eeb` |
| source/tests/fixtures/dev3-catalog-create/native3/manifest.json | `e648b0bc4fb8ccf5f258cec6d521128daef6e59f3f9a20825d19eb81d68555df` |
