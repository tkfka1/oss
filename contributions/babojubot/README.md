# BaboJUBot

저장소: [babo-jeonguk/BaboJUBot](https://github.com/babo-jeonguk/BaboJUBot)

## Kiro CLI 연결

![풀 리퀘스트 303](images/pr-303.png)

- 풀 리퀘스트: [#303](https://github.com/babo-jeonguk/BaboJUBot/pull/303) `feat(runtime): connect Kiro CLI with this computer's login`
- 머지: 2026-11-27 19:22 UTC
- 변경: 15개 파일, 추가 2512, 삭제 20

`BABOJUBOT_PROVIDERS`에 `kiro`가 있으면 이 컴퓨터의 `kiro-cli acp`로 ACP v1 세션을 엽니다. 로그인은 `~/.kiro`를 쓰고, 컨테이너 격리 실행은 지원하지 않으면 그 컴퓨터로 우회하지 않습니다. 모델 목록은 CLI에서 조회합니다.

## Grok Build 연결

![풀 리퀘스트 304](images/pr-304.png)

- 풀 리퀘스트: [#304](https://github.com/babo-jeonguk/BaboJUBot/pull/304) `feat(runtime): connect Grok Build with this computer's login`
- 머지: 2026-11-27 19:42 UTC
- 변경: 10개 파일, 추가 518, 삭제 18

`grok` 제공자를 이 컴퓨터의 `grok agent` CLI에 연결합니다. 호스트된 Grok API가 아니라 `grok login`으로 만든 `~/.grok` 로그인을 씁니다. 격리 실행은 Kiro 연결과 같이, 지원하지 않으면 실행하지 않습니다. 모델 목록은 `grok models` 출력으로 확인합니다.

## README의 CI 상태

![풀 리퀘스트 204](images/pr-204.png)

- 풀 리퀘스트: [#204](https://github.com/babo-jeonguk/BaboJUBot/pull/204) `docs: show CI status and note the pinned pnpm version in the README`
- 머지: 2026-11-16 17:02 UTC
- 변경: `README.md` 추가 4

README 맨 위에 `scaffold.yml` CI 배지를 달고, pnpm이 `package.json`의 `packageManager`로 고정된다는 안내를 한 문장 넣었습니다.

## 기여 가이드의 라이선스 문장

![풀 리퀘스트 202](images/pr-202.png)

- 풀 리퀘스트: [#202](https://github.com/babo-jeonguk/BaboJUBot/pull/202) `docs: fix the outdated license note in the contributing guide`
- 이슈: [#201](https://github.com/babo-jeonguk/BaboJUBot/issues/201)
- 머지: 2026-11-16 17:00 UTC
- 변경: `CONTRIBUTING.md` 1줄. 추가 1, 삭제 1

MIT를 고른 뒤에도 기여 가이드 끝이 "배포 라이선스는 아직 선택하지 않았습니다"로 남아 있었습니다. 그 문장을 MIT와 `LICENSE` 링크로 바꿨습니다.
