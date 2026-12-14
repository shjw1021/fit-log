# Claude 작업 가이드 — 식단·운동 관리 앱

## 구조
- 앱 전체가 `index.html` 하나에 있다(HTML·CSS·JS 인라인, 빌드 없음). 외부 리소스는 Google Fonts(IBM Plex Sans KR)뿐이다.
- 스크립트는 `<body>` 끝의 `{ ... }` 블록 하나다. 섹션 순서: 음식 데이터(`RAW`) → 저장소 → 목표 계산(`targets`) → 오늘 기록 → 맞춤 식단(`genPlan`, `solve`) → 목표 설정 → 음식 DB → 운동(`EXR`, `DT`, `splitFor`, `dose`, `workoutFor`) → 라우팅 → 계정 동기화.
- 탭은 hash 라우팅을 쓴다: `#today`, `#workout`, `#plan`, `#goal`, `#foods`.

## 데이터 (호환성 유지 필수)
- 저장 키는 바꾸지 않는다: `profile`, `custom`, `weights`, `plan`, `wset`, `log-YYYY-MM-DD`, `wo-YYYY-MM-DD`.
- localStorage에는 접두사 `diet:`를 붙여 저장한다. claude.ai에서는 `claude.use('db')`의 `data/users/<uid>/<key>` 문서에 `{v: JSON문자열}`로 저장한다.
- 식단 기록 항목 `{id,n,g,m,k,C,P,F,Na,at}`, 운동 기록 `{d:{종목명:1}, kg:{종목명:'60'}}`. 필드를 추가하는 건 괜찮지만, 이름을 바꾸거나 없애면 기존 기록이 깨진다.
- 운동 기록은 종목 이름으로 연결되므로, `EXR`의 종목 이름을 바꾸면 과거 체크·중량이 끊긴다.

## 배포
- claude.ai 아티팩트 slug: `192c3e51-165e-45ee-b00c-a91a93dc48b8` ("식단·운동 관리"). 수정한 뒤에는 같은 slug로 `index.html`을 다시 게시하고, capabilities(`db`, `user`)는 유지한다.
- 커밋 메시지는 한국어로 짧게 쓴다.

## 규칙
- 날짜는 로컬 날짜(`ds()`)를 쓴다. `toISOString`은 쓰지 않는다.
- 사용자 데이터는 `esc()`나 textContent로 넣는다.
- 안전장치를 유지한다: 최소 칼로리(남 1500 / 여 1200), 저체중 목표 경고, 주 7일 운동 시 회복일.
