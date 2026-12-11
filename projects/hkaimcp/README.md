# hkaimcp

![템플릿 서비스의 메모 화면](images/screen.png)

- 저장소: [tkfka1/hkaimcp](https://github.com/tkfka1/hkaimcp)
- 릴리스: [v1.0.0](https://github.com/tkfka1/hkaimcp/releases/tag/v1.0.0)
- 만든 날: 2026-12-08
- 언어: TypeScript
- 라이선스: MIT

MCP 서비스를 Grok Bot, OpenAI dots, Meta Muse, Paseo, Codex, Claude Code에 연결하는 라이브러리와 서비스 템플릿입니다. kongroo-dot, hkwallet, 등용문이 따로 만들던 연결 코드를 한곳에 모았습니다.

- `packages/hkaimcp`: 런타임 의존성 없는 라이브러리입니다. MCP용 OAuth 2.1 인가 서버, 알림 엔진(받는 곳, 재시도, Grok 키 교체, MCP events 구독, 안 읽은 알림)과 MCP 알림 도구, 서명된 웹훅 전송과 SSRF 방어, Grok·Standard Webhooks 서명을 담았습니다.
- `hkaimcp check`: 돌고 있는 MCP 서비스가 클라이언트가 기대하는 대로 답하는지 점검하는 명령입니다. 어떤 언어로 만든 서비스든 주소만 있으면 됩니다.
- `template`: 바로 돌아가는 MCP 서비스입니다. Hono, MCP SDK, hkaimcp, [hkaiservice](../hkaiservice/README.md) 화면으로 이뤄져 있고 `npm start`로 돌아갑니다. 위 화면이 템플릿의 예시 기능인 메모입니다.

```sh
# 새 서비스
npx degit tkfka1/hkaimcp/template my-service

# 기존 서비스에 라이브러리만 (npm이 아니라 GitHub Release에서 받습니다)
npm i https://github.com/tkfka1/hkaimcp/releases/download/v1.0.0/hkaimcp-1.0.0.tgz

# 돌고 있는 서비스 점검
npx -y --package https://github.com/tkfka1/hkaimcp/releases/download/v1.0.0/hkaimcp-1.0.0.tgz hkaimcp check https://내-서비스/mcp
```

kongroo-dot, hkwallet, 등용문 모두 OAuth와 알림을 hkaimcp로 옮겨 운영 중이고, 세 서비스와 템플릿 모두 `hkaimcp check`를 실패 없이 통과합니다.

1.0부터 공개 API를 유의적 버전으로 지킵니다([STABILITY.md](https://github.com/tkfka1/hkaimcp/blob/main/STABILITY.md)). 문서는 영어가 기본이고 한국어판(`*.ko.md`)이 함께 있습니다. SQLite와 PostgreSQL 저장소를 지원하고, 알림은 여러 프로세스에서 보내도 한 번씩만 갑니다.

## AI 에이전트로 쓰기

코딩 에이전트에게 붙여 넣는 문장, AGENTS.md 스니펫, Claude Code 스킬, `llms.txt`가 저장소에 있습니다. 자세한 문장은 [저장소 README](https://github.com/tkfka1/hkaimcp#ai-에이전트에게-맡기기)에 있습니다.

```text
tkfka1/hkaimcp 템플릿으로 <무엇을 하는> MCP 서비스를 만들어 줘.
`npx degit tkfka1/hkaimcp/template <폴더 이름>`으로 시작하고, 복사된 AGENTS.md를 따라.
```

## 확인

웹훅 서명은 kongroo-dot 구현과 바이트 단위로 같은지, OAuth는 공식 MCP SDK 클라이언트로 처음부터 끝까지 테스트합니다. CI는 Node 22·24 테스트와, 템플릿 복사본을 설치·테스트·실행하는 것까지 확인합니다.

AI에게 주는 문장은 두 에이전트로 시험했습니다. Grok Build는 빈 폴더에서 "읽을 책 목록" 서비스를 만들었고(테스트 18개 통과, OAuth·승인 화면 코드는 그대로), Claude Code는 직접 만든 웹훅 코드를 hkaimcp로 바꿨습니다(알림 본문 유지, 내부 주소 차단 테스트 추가).
