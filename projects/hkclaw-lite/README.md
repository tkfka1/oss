# hkclaw-lite

![hkclaw-lite 관리 화면](images/screen.png)

- 저장소: [tkfka1/hkclaw-lite](https://github.com/tkfka1/hkclaw-lite)
- 만든 날: 2026-04-04
- 언어: JavaScript
- 라이선스: MIT

Discord, Telegram, KakaoTalk 에이전트를 웹 어드민으로 운영하는 경량 런타임입니다. 설치는 npm입니다.

```bash
npm install -g hkclaw-lite
```

기본 화면은 `http://127.0.0.1:5687` 입니다. 에이전트는 Codex, Claude, Gemini, 로컬 LLM, command 중 실행 주체를 고르고, 채널은 대화가 들어가는 경로입니다. 반복 작업은 어드민의 예약 화면이나 `hkclaw-lite schedule`로 채널에 붙입니다. Node.js 24 이상이 필요하고, 각 AI CLI는 이 패키지 안에 들어 있지 않아 그 컴퓨터에 따로 설치합니다.

## 이전판 hkclaw

![hkclaw 관리 화면](images/hkclaw.png)

- 저장소: [tkfka1/hkclaw](https://github.com/tkfka1/hkclaw)
- 만든 날: 2026-03-30

hkclaw-lite 이전 판입니다. 같은 웹 어드민 구조에 `hkclaw onboard` 첫 실행 마법사(관리자 비밀번호, 릴레이 주소, systemd 등록)가 있습니다.

