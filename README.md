# Nomad Studio — 가상 사무실 (Virtual Office)

이 브랜치(`gh-pages`)는 NOMAD STUDIO 가상 사무실 대시보드의 배포본입니다. `main` 브랜치와는 무관합니다.
https://liminho-jeju.github.io/funny/

- `index.html` — 오피스 UI. 디터 람스(Dieter Rams) / Braun 톤 v2. 부서별 책상·모니터·작동 LED·진행률·작업 말풍선이 상태에 따라 움직입니다.
- `studio_state.json` — 부서 상태·요약 메트릭·결재함·최근 로그. 페이지가 5초마다 다시 읽습니다.
- `approvals/` — 결재 대기 기안서(.md). `studio_state.json`의 `approvals[]`에 경로를 넣으면 목록에서 클릭해 바로 읽습니다.
- `archive/` — 지난 기안서 보관.

상태를 바꾸려면 `studio_state.json`만 이 브랜치에서 교체해 커밋하면 됩니다.
`agents[].status` 값: `working` · `reviewing` · `approval` · `done` · `idle`
