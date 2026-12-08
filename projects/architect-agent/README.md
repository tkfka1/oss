# architect-agent

![설계 화면 목업](images/screen.png)

- 저장소: [tkfka1/architect-agent](https://github.com/tkfka1/architect-agent)
- 만든 날: 2026-11-29
- 언어: HTML (프롬프트, 템플릿, UI 목업)
- 라이선스: MIT

소프트웨어 아키텍처를 설계하는 에이전트입니다. 요구사항을 정리하고, 대안 2~3개를 비용과 복잡도로 비교하고, 결과를 Mermaid 다이어그램과 ADR로 남깁니다.

프롬프트와 템플릿은 특정 도구에 묶이지 않고, 지금은 Kiro CLI 설정을 함께 둡니다. 읽기는 자유롭고, 쓰기는 `docs/architecture/**`만 허용합니다. 웹 검색과 가져오기는 호출할 때마다 승인을 받습니다.

```sh
mkdir -p .kiro/agents
cp adapters/kiro/architect.json .kiro/agents/architect.json
kiro-cli chat --agent architect
```

위 화면은 [hkaiservice](../hkaiservice/README.md)로 만든 UI 목업이며, 아직 에이전트와 연결되지 않았습니다. 초안 단계라 평가 자동화와 다른 도구 어댑터는 없습니다.
