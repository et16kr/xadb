# XADB PR #73 Catalog native 실행 전 독립 검토

2026-12-12 KST · 검토자 `/root/cat_native_review` · **ACCEPT** · 필수 지적 0건

## 범위와 근거

`bf46270030c1d5585af6643dde13819e28a437a6`에서 `cebaef5fbc8d65932cdba56ef20de9f779a70aac`까지의 변경을 확인했다. 대상 tree는 `98f721e90c9b76c9ed546bd2da28b2823a5e1b7d`다. 기존 D2 검토가 지정한 24개 blob을 이 head와 대조했다. 이전 검토가 남긴 CAT native 미실행 사례만 허용한다. 별도 제품 시험을 실행하지 않았다.

- 복구가 READY를 거친 뒤 `query`에서 Full `lookup_catalog`가 `lookup`, `select`, 변경된 `load_catalog`와 `capture_catalog`를 호출한다. N01은 두 CREATE의 ACK 후 T와 U의 존재를 확인하고, N02는 CLR durable 지점에서 끊긴 뒤 재진입해 미커밋 T가 보이지 않는지 확인한다. N03은 sync 뒤 결과 불명인 CREATE가 ACK 없이 복구돼 조회되는지 검사한다.
- `query`는 조회 전에 `prepare_catalog`를 호출한다. 이 세 사례는 새 Full 조회의 복구 결합을 검증한다. 퇴거 직후 실제 재적재와 보호 집합의 증명은 별도 CEV 사례에 속한다.
- `plan.json`과 `scripts/dev3_catalog_native.py`의 selector, 단계, LSN, 절단 지점과 예산을 대조했다. N01, N02, N03 순서로 각각 한 번만 실행하며 첫 실패에 중단한다. 원 한도는 각 사례 30초(작업 29초, 최종 감사 1초), 여유 공간 60 GiB와 추가 예약분, DB 32 MiB, snapshot 128 MiB, 전체 산출물 1 GiB, 주소 공간 1 GiB, file 3개, fd 6개다. 검토 시점 여유는 약 144 GiB이며 실행기의 매 단계 검사를 유지한다.
- 지정 입력 7,487개 전부를 Git의 경로·모드·blob과 대조했고 파일 길이와 SHA-256을 두 manifest에서 검산했다. Cargo의 마지막 build-finished는 성공이고 유일한 test ELF와 실행 파일이 같은 inode다. 선택한 worker 이름이 바이너리에 있다. Oracle은 고정 manifest 56행, checkpoint 16건, raw 221개 5,794,810바이트다. raw별 길이와 digest를 검산했다. 실행 전 원 판정·증거와 예정된 결과를 구분한다.

## 검산한 식별자

| 항목 | SHA-256 |
| --- | --- |
| gate input | `ce90b190c631d8a8e48b49dbec64c7358dd6aacb6aed2dd4f5f9d8573fefb7fb` |
| plan.json | `64131584dd33cd0878156c183e89bbeb27202f60b124c517e5ce70dd4d9df572` |
| source-sha256.json | `930eac83a32d3e72bc20476ae30f97fa054f59a8394bcdfc97ff7bdad94f0d0f` |
| source-files.json | `2a8a93af63f45357fb1ee4849b3e15999eb6700f77405b705d638d8348cd3f9b` |
| controller | `f697828781df43bafa7bcf4ea47e19b83946b89ce53017ac04f98c99cf664160` |
| input-plan.json | `f6e0dd554a91931cc8e048e775a666dacd777f0c1c3285abed6773ec15f21eeb` |
| oracle manifest | `e648b0bc4fb8ccf5f258cec6d521128daef6e59f3f9a20825d19eb81d68555df` |
| toolchain.log | `de208b31b8a4ed666d4c475f04f879ff1b2528542472abd0bb176f6b81a931e3` |
| build.log | `2b6220849fa3ed02e10271c6c110d54f1a2da7024d2be037d05ab6edb9321398` |
| build.jsonl | `79b7db4c7c6a183d1c8452166929457d7e8cd97c0b9cb2cd704bff8b044b6bc1` |
| ELF | `4fca6d0ab86107e6176fa0d13083637b656c14712427df9ee9547035c8dddff9` |
