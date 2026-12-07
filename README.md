# 오픈소스 기여

[tkfka1](https://github.com/tkfka1)이 다른 저장소에 보낸 풀 리퀘스트 기록입니다.

넣는 기준은 두 가지입니다.

- 머지된 풀 리퀘스트
- 리뷰 피드백을 받은 뒤 그 풀 리퀘스트로는 진행이 멈춘 것

본인 조직 `hkyo-lab`의 배포 풀 리퀘스트는 넣지 않습니다. 다른 프로젝트의 소스 코드도 이 저장소에 복사하지 않습니다. 각 항목은 원본 풀 리퀘스트로 연결됩니다.

시각은 UTC입니다.

## 머지됨

### Kubernetes 문서 — kubectl 용어집 링크

- 저장소: [kubernetes/website](https://github.com/kubernetes/website)
- 풀 리퀘스트: [#59332](https://github.com/kubernetes/website/pull/59332) `[ko] Fix kubectl glossary full_link`
- 이슈: [#59248](https://github.com/kubernetes/website/issues/59248)
- 머지: 2026-12-02 05:17
- 변경: `content/ko/docs/reference/glossary/kubectl.md` 1줄. 추가 1, 삭제 1
- 리뷰: [jihoon-seo](https://github.com/jihoon-seo)가 수정 없이 `lgtm`, `approve`

한국어 kubectl 용어집의 `full_link`가 없는 주소 `/docs/user-guide/kubectl-overview/`를 가리키고 있었습니다. `/docs/reference/kubectl/`로 바꿨습니다. 문서의 `glossary_tooltip`은 이 값에 언어 접두사를 붙여서, 한국어 페이지의 **kubectl**을 누르면 `/ko/docs/reference/kubectl/`로 갑니다. 설명 문장과 영어 문서는 바꾸지 않았습니다.

이전에는 그 클릭이 404였습니다.

![이전 링크는 404](images/before-404.png)

지금은 한국어 kubectl 문서가 열립니다.

![이후 링크는 kubectl 문서](images/after-kubectl.png)

링크가 있는 자리입니다. 노란 표시가 그 단어입니다. 마우스를 올리면 나오는 "쿠버네티스 클러스터와 통신하기 위한 커맨드라인 툴."은 원래 있던 `short_description`입니다.

![노드 문서의 kubectl 툴팁](images/nodes-tooltip.png)

화면 위 검은 줄은 주소가 보이게 덧붙인 표시입니다. 그 아래는 2026-12-07에 연 [kubernetes.io](https://kubernetes.io) 화면입니다. 문서 화면은 [CC BY 4.0](https://git.k8s.io/website/LICENSE), © 2026 The Kubernetes Authors입니다.

### Paseo — OpenCode 런타임 재확인

- 저장소: [getpaseo/paseo](https://github.com/getpaseo/paseo)
- 풀 리퀘스트: [#9593](https://github.com/getpaseo/paseo/pull/9593) `fix(opencode): re-probe a v1 runtime when the provider is refreshed`
- 이슈: [#9583](https://github.com/getpaseo/paseo/issues/9583)
- 머지: 2026-11-14 11:00
- 변경: 2개 파일, 추가 115, 삭제 0
  - `packages/server/src/server/agent/providers/opencode/runtime-client.ts`
  - `packages/server/src/server/agent/providers/opencode/runtime-client.test.ts`

데몬이 떠 있는 동안 OpenCode가 1.x에서 2.x로 바뀌면, 클라이언트가 성공한 1.x 버전 확인을 계속 들고 있었습니다. 예전 서버가 끝난 뒤 요청이 실패했고, 제공자를 새로고침해도 클라이언트를 다시 만들지 않아 데몬 재시작만 회복 방법이었습니다. 강제 새로고침 때 저장된 v1 선택을 버리고 바이너리를 다시 확인하도록 고쳤습니다.

### BaboJUBot — Kiro CLI 연결

- 저장소: [babo-jeonguk/BaboJUBot](https://github.com/babo-jeonguk/BaboJUBot)
- 풀 리퀘스트: [#303](https://github.com/babo-jeonguk/BaboJUBot/pull/303) `feat(runtime): connect Kiro CLI with this computer's login`
- 머지: 2026-11-27 19:22
- 변경: 15개 파일, 추가 2512, 삭제 20

`BABOJUBOT_PROVIDERS`에 `kiro`가 있으면 이 컴퓨터의 `kiro-cli acp`로 ACP v1 세션을 엽니다. 로그인은 `~/.kiro`를 쓰고, 컨테이너 격리 실행은 지원하지 않으면 그 컴퓨터로 우회하지 않습니다. 모델 목록은 CLI에서 조회합니다.

### BaboJUBot — Grok Build 연결

- 저장소: [babo-jeonguk/BaboJUBot](https://github.com/babo-jeonguk/BaboJUBot)
- 풀 리퀘스트: [#304](https://github.com/babo-jeonguk/BaboJUBot/pull/304) `feat(runtime): connect Grok Build with this computer's login`
- 머지: 2026-11-27 19:42
- 변경: 10개 파일, 추가 518, 삭제 18

`grok` 제공자를 이 컴퓨터의 `grok agent` CLI에 연결합니다. 호스트된 Grok API가 아니라 `grok login`으로 만든 `~/.grok` 로그인을 씁니다. 격리 실행은 Kiro 연결과 같이, 지원하지 않으면 실행하지 않습니다. 모델 목록은 `grok models` 출력으로 확인합니다.

### BaboJUBot — README의 CI 상태

- 저장소: [babo-jeonguk/BaboJUBot](https://github.com/babo-jeonguk/BaboJUBot)
- 풀 리퀘스트: [#204](https://github.com/babo-jeonguk/BaboJUBot/pull/204) `docs: show CI status and note the pinned pnpm version in the README`
- 머지: 2026-11-16 17:02
- 변경: `README.md` 추가 4

README 맨 위에 `scaffold.yml` CI 배지를 달고, pnpm이 `package.json`의 `packageManager`로 고정된다는 안내를 한 문장 넣었습니다.

### BaboJUBot — 기여 가이드의 라이선스 문장

- 저장소: [babo-jeonguk/BaboJUBot](https://github.com/babo-jeonguk/BaboJUBot)
- 풀 리퀘스트: [#202](https://github.com/babo-jeonguk/BaboJUBot/pull/202) `docs: fix the outdated license note in the contributing guide`
- 이슈: [#201](https://github.com/babo-jeonguk/BaboJUBot/issues/201)
- 머지: 2026-11-16 17:00
- 변경: `CONTRIBUTING.md` 1줄. 추가 1, 삭제 1

MIT를 고른 뒤에도 기여 가이드 끝이 "배포 라이선스는 아직 선택하지 않았습니다"로 남아 있었습니다. 그 문장을 MIT와 `LICENSE` 링크로 바꿨습니다.

## 피드백 이후 멈춤

### Paseo — 저장된 Kiro V2·V3 세션 가져오기

- 저장소: [getpaseo/paseo](https://github.com/getpaseo/paseo)
- 풀 리퀘스트: [#12045](https://github.com/getpaseo/paseo/pull/12045) `fix(kiro): import saved V2 and V3 sessions`
- 이슈: [#10563](https://github.com/getpaseo/paseo/issues/10563)
- 연 시각: 2026-12-04 14:20
- 상태: 열림. 머지되지 않음
- 변경: 추가 252, 삭제 9

Kiro V2로 저장된 대화가 Import Session에 나오지 않던 문제를, V2는 CLI 목록으로 찾고 V3는 ACP 세션 조회로 찾아 합치도록 고친 풀 리퀘스트입니다.

2026-12-04 15:30에 `paseo-bot`이 이렇게 답했습니다. Paseo 작업은 풀 리퀘스트가 아니라 이슈로 진행하고, [#10563](https://github.com/getpaseo/paseo/issues/10563)이 차례가 되면 집어 들며, 이 변경을 바탕으로 고치면 작성자를 co-author로 남긴다는 내용입니다. 줄 단위 코드 리뷰는 없습니다. 거절로 닫히지는 않았고, 이 풀 리퀘스트를 더 고쳐서 머지하는 경로는 아닙니다.
