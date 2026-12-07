# Paseo

저장소: [getpaseo/paseo](https://github.com/getpaseo/paseo)

## 머지됨 — OpenCode 런타임 재확인

![풀 리퀘스트 9593](images/pr-9593.png)

- 풀 리퀘스트: [#9593](https://github.com/getpaseo/paseo/pull/9593) `fix(opencode): re-probe a v1 runtime when the provider is refreshed`
- 이슈: [#9583](https://github.com/getpaseo/paseo/issues/9583)
- 머지: 2026-11-14 11:00 UTC
- 변경: 2개 파일, 추가 115, 삭제 0
  - `packages/server/src/server/agent/providers/opencode/runtime-client.ts`
  - `packages/server/src/server/agent/providers/opencode/runtime-client.test.ts`

데몬이 떠 있는 동안 OpenCode가 1.x에서 2.x로 바뀌면, 클라이언트가 성공한 1.x 버전 확인을 계속 들고 있었습니다. 예전 서버가 끝난 뒤 요청이 실패했고, 제공자를 새로고침해도 클라이언트를 다시 만들지 않아 데몬 재시작만 회복 방법이었습니다. 강제 새로고침 때 저장된 v1 선택을 버리고 바이너리를 다시 확인하도록 고쳤습니다.

## 피드백 이후 멈춤 — 저장된 Kiro 세션 가져오기

![풀 리퀘스트 12045](images/pr-12045.png)

- 풀 리퀘스트: [#12045](https://github.com/getpaseo/paseo/pull/12045) `fix(kiro): import saved V2 and V3 sessions`
- 이슈: [#10563](https://github.com/getpaseo/paseo/issues/10563)
- 연 시각: 2026-12-04 14:20 UTC
- 상태: 열림. 머지되지 않음
- 변경: 추가 252, 삭제 9

Kiro V2로 저장된 대화가 Import Session에 나오지 않던 문제를, V2는 CLI 목록으로 찾고 V3는 ACP 세션 조회로 찾아 합치도록 고친 풀 리퀘스트입니다.

2026-12-04 15:30 UTC에 `paseo-bot`이 답했습니다. Paseo 작업은 풀 리퀘스트가 아니라 이슈로 진행하고, [#10563](https://github.com/getpaseo/paseo/issues/10563)이 차례가 되면 집어 들며, 이 변경을 바탕으로 고치면 작성자를 co-author로 남긴다는 내용입니다. 줄 단위 코드 리뷰는 없습니다. 거절로 닫히지는 않았고, 이 풀 리퀘스트를 더 고쳐서 머지하는 경로는 아닙니다.
