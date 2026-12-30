# Claude 작업 가이드 — 식단·운동 관리 앱

## 구조
- 앱 전체가 `index.html` 하나에 있다(HTML·CSS·JS 인라인, 빌드 없음). 외부 리소스는 없다(시스템 글꼴).
- 스크립트는 `<body>` 끝의 `{ ... }` 블록 하나다. 섹션 순서: 음식 데이터(`RAW`) → 저장소 → 목표 계산(`targets`) → 오늘 기록 → 식단 템플릿(`TPL`, `solve`) → 목표 설정 → 기록 동기화(`collectAll`, `mergeVal`) → 영양 자동 검색·스마트 식단(`parseAI`/`parseLocal` 문장 입력 분석, `lights` 신호등, `cautions`, `recos` 다음 끼니 추천, `aiRun` AI 코치) ← (`lookupFood`: claude.ai는 `sample` + 웹 검색, GitHub 웹은 Open Food Facts) → 운동 부위 기록(`PARTS` 부위 칩, `TPARTS` 분할→계획 부위, `basePlan`은 요일별 계획 부위만 돌려줌, `weekAdj`는 기록한 부위에 맞춰 이번 주 남은 분할을 다시 배치, `workoutFor`는 못 한 날을 같은 주 쉬는 날로 보충(계획 변경 안내 문구는 화면에 표시하지 않음, 주간 칸의 '보충'으로만 보임); 종목 목록·세트·중량 추천은 없앰. `EXR`·`DT`·`FOCUS`·`splitFor`는 분할과 도감용으로 남김) → 운동 도감(`POSE` 막대인형 자세 2프레임, `EXI` 종목별 근육·효과·주의, `openEx` 시트, `renderDex`; 운동 탭의 버튼(`data-page`)으로 전체 화면 `#dexPage`·`#setPage`(설정)·`#guidePage`(운동 가이드)를 `openPage`/`closePage`로 열고 닫음) → 야간모드(`diet-ui-theme` 로컬 키, data-theme; 오른쪽 위 아이콘 버튼 `#thBtn`, 옆에 Claude 채팅 링크 `#chatBtn` → 이 앱을 만든 세션 https://claude.ai/code/session_01BRfZLxzncrdDd9X14fypWo) → 동기부여(`stats`, `missions`, 출석 달력 `renderCal`·`jumpDay`, 마스코트 `FACE`, `BADGE` 스티커, `confetti`) → 라우팅 → 계정 동기화.
- 헤더 제목은 '데뷔 하루 전'. 탭은 hash 라우팅을 쓴다: `#today`(미션·오늘 요약·출석 달력), `#workout`, `#plan`(식단 탭: 날짜 이동·문장 입력·칼로리 링 + 전체 화면 `#diagPage` 진단(신호등·주의·AI 코치)·`#recoPage` 식단 추천·`#mealPage` 끼니 기록·`#dcalPage` 식단 캘린더(`renderDietCal`·`dayDiag`: 날마다 신호등 진단 결과를 좋음/주의/경고 색과 가장 큰 문제(예: 단백↓)로 표시, 날짜 누르면 그날 진단 창 열기); 블록 순서: 입력 → 칼로리 링 → 메뉴), `#goal`(메뉴 → 전체 화면 `#tgtPage` 하루 목표·`#infoPage` 내 정보·`#wtPage` 체중 기록·`#stkPage` 스티커·`#syncPage` 기록 옮기기). 음식 탭(`#foods`)은 없앴다(음식 DB `RAW`·`custom`은 입력 분석·추천에 계속 쓰고, 새 음식은 자동 검색 '추가'로 `custom`에 들어감). 7일 맞춤 식단 화면은 없앴다(`genPlan`·`TPL`·`solve`는 추천에 계속 씀, 저장 키 `plan`은 호환용으로 남김).

## 데이터 (호환성 유지 필수)
- 저장 키는 바꾸지 않는다: `profile`, `custom`, `weights`, `plan`, `wset`, `log-YYYY-MM-DD`, `wo-YYYY-MM-DD`.
- localStorage에는 접두사 `diet:`를 붙여 저장한다. claude.ai에서는 `claude.use('db')`의 `data/users/<uid>/<key>` 문서에 `{v: JSON문자열}`로 저장한다.
- 식단 기록 항목 `{id,n,g,m,k,C,P,F,Na,at}`, 운동 기록 `{d:{부위:1}, st:'skip'}`(예전 기록의 종목명 키는 읽을 때 `wl()`이 부위로 바꿔 보여줌, kg·rpe는 예전 호환용). 필드를 추가하는 건 괜찮지만, 이름을 바꾸거나 없애면 기존 기록이 깨진다.
- 운동 기록은 부위 이름(`PARTS`)으로 연결되므로 부위 이름을 바꾸지 않는다.

## 동기화
- claude.ai 아티팩트와 GitHub Pages(https://shjw1021.github.io/fit-log/)는 저장소가 달라 자동 동기화가 안 된다. 목표 설정 탭의 내보내기/가져오기(`FITLOG1` + JSON)로 합친다. 기록은 id·날짜·이름 기준 합집합, 프로필·설정은 가져온 쪽 우선.
- 저장 키나 기록 형식을 바꾸면 `KEYRE`와 `mergeVal`도 함께 고친다.

## 배포
- claude.ai 아티팩트 slug: `192c3e51-165e-45ee-b00c-a91a93dc48b8` ("식단·운동 관리"). 수정한 뒤에는 GitHub `main`에 커밋·푸시하고(Pages 자동 반영), 같은 slug로 `index.html`을 다시 게시하고, capabilities(`db`, `user`, `sample`{webSearch})는 유지한다.
- 커밋 메시지는 한국어로 짧게 쓴다.

## 규칙
- `EXR`에 종목을 추가하면 `EXI`에도 같은 이름으로 자세(`POSE` 키)·근육·효과·팁·주의를 넣는다.
- 스마트 식단 문구는 굶기·극단적 제한을 권하지 않는다. 칼로리 부족(저녁까지 45~60% 미만)도 경고한다.
- 1회량은 `myServ()`로 개인화한다(곡류·단백질 중 개수 단위가 아닌 음식만 목표 칼로리/2000 비율, 0.7~1.4배).
- 목표 몸매는 `wset.bodies` 배열(복수 선택, 예전 `wset.body`도 읽음).
- 동기부여 보상은 기록·단백질·운동·휴식 같은 건강한 행동에만 준다. 적게 먹기나 칼로리 적자에 보상하는 미션·배지는 만들지 않는다.
- 디자인: 아이폰 기본 앱 스타일. 시스템 글꼴, 배경 `--bg`(#f2f2f7/#000) 위 흰 카드(`--card`), 테두리·그림자 없음, 강조색은 파란색 `--acc` 하나. 초록·주황·빨강(`--cF`·`--cC`·`--cP`)은 상태 표시에만 쓰고 '좋음'은 회색. 옛 파스텔 변수(`--butter` 등)는 모두 `--fill` 회색. 맨 뒤 iOS 오버라이드 CSS 블록이 우선한다. 설명 문구는 최소로 둔다.
- 날짜는 로컬 날짜(`ds()`)를 쓴다. `toISOString`은 쓰지 않는다.
- 사용자 데이터는 `esc()`나 textContent로 넣는다.
- 안전장치를 유지한다: 최소 칼로리(남 1500 / 여 1200), 저체중 목표 경고, 주 7일 운동 시 회복일.
