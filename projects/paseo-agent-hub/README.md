# Paseo 에이전트허브

![호스트가 없는 에이전트허브](images/screen.png)

- 저장소: [tkfka1/paseo-agent-hub](https://github.com/tkfka1/paseo-agent-hub)
- 만든 날: 2026-12-05
- 언어: TypeScript
- 라이선스: MIT

여러 [Paseo](https://paseo.sh) 데몬의 에이전트를 한 웹 화면에서 보는 자체 호스트 대시보드입니다. 허브 서버가 Paseo SDK로 데몬에 접속하고, 에이전트와 작업 공간 목록을 WebSocket으로 브라우저에 보냅니다. 브라우저는 허브만 상대하고, 데몬 비밀번호는 허브 서버에 남습니다. 화면 문구는 한국어입니다.

카드는 내가 만든 그룹으로 보거나, 프로젝트와 작업 공간 아래로 볼 수 있습니다. 카드를 누르면 오른쪽 창이 열리고, 가장자리로 끌어 창을 나눌 수 있습니다.
