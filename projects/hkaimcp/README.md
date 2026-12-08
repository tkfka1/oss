# hkaimcp

![템플릿 서비스의 메모 화면](images/screen.png)

- 저장소: [tkfka1/hkaimcp](https://github.com/tkfka1/hkaimcp)
- 만든 날: 2026-12-08
- 언어: TypeScript
- 라이선스: MIT

MCP 서비스를 Grok Bot, OpenAI dots, Meta Muse, Paseo, Codex, Claude Code에 연결하는 라이브러리와 서비스 템플릿입니다. kongroo-dot, hkwallet, 등용문이 따로 만들던 연결 코드를 한곳에 모았습니다.

- `packages/hkaimcp`: 런타임 의존성 없는 라이브러리입니다. OAuth 2.1 인가 서버, 서명된 웹훅 전송과 SSRF 방어, Grok·Standard Webhooks 서명, MCP 이벤트를 담았습니다.
- `template`: 바로 돌아가는 MCP 서비스입니다. Hono, MCP SDK, hkaimcp, [hkaiservice](../hkaiservice/README.md) 화면, Dockerfile로 이뤄져 있습니다. 위 화면이 템플릿의 예시 기능인 메모입니다.

```sh
npx degit tkfka1/hkaimcp/template my-service
```

웹훅 서명은 kongroo-dot 구현과 바이트 단위로 같은지 테스트하고, OAuth는 공식 MCP SDK 클라이언트로 처음부터 끝까지 테스트합니다.
