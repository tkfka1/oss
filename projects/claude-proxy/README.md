# claude-proxy

![문서 화면 로그인](images/screen.png)

- 저장소: [tkfka1/claude-proxy](https://github.com/tkfka1/claude-proxy)
- 만든 날: 2026-04-23
- 언어: JavaScript
- 라이선스: PolyForm Noncommercial 1.0.0

`claude` CLI를 뒤에서 실행해, 바깥에서는 Anthropic Messages API처럼 보이게 하는 프록시입니다. 클라이언트가 `POST /v1/messages`를 보내면 요청을 CLI 프롬프트로 바꿔 실행하고, 결과를 Messages API 형식으로 다시 돌려줍니다.

- `/v1/messages`, `/v1/models`, 상태 확인(`/health`, `/ready`, `/metrics`)을 제공합니다.
- 동시 요청 수와 대기열을 제한하고, 상태는 Redis에 둡니다.
- 비밀번호로 들어가는 문서 화면에서 Claude CLI 로그인과 로그아웃을 웹으로 처리합니다.
- Docker Compose와 Helm 차트로 배포합니다.
