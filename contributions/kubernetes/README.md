# Kubernetes 문서

- 저장소: [kubernetes/website](https://github.com/kubernetes/website)
- 풀 리퀘스트: [#59332](https://github.com/kubernetes/website/pull/59332) `[ko] Fix kubectl glossary full_link`
- 이슈: [#59248](https://github.com/kubernetes/website/issues/59248)
- 머지: 2026-12-02 05:17 UTC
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
