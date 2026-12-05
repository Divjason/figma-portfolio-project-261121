# MoviePick 리서치 문서 12 — 사용자 여정 문서화

- 프로젝트: MoviePick
- 역할: UX Research Documentation Specialist
- 단계: 리서치 문서 12. User Journey Map 문서화
- 작성일: 2026-11-21
- 상태: Notion 비공개 초안 저장. 화면 반영과 효과는 검증 전. 로그인 후 저장 성공은 미실행
- 기준 분석: [research/10_journey_analysis.md](10_journey_analysis.md)
- 기준 개선안: [research/11_journey_solution.md](11_journey_solution.md)
- 화면 검증: [research/08_playwright_journey.md](08_playwright_journey.md)
- 콘텐츠 추출: [research/09_firecrawl_journey.md](09_firecrawl_journey.md)
- 페르소나: [research/05_persona_definition.md](05_persona_definition.md)
- Notion: [MoviePick / 08. User Journey Map](https://app.notion.com/p/41fa44c22fe381eeb306c1e1eac7a83f)

이 문서는 문서 10과 문서 11을 Notion 페이지로 옮긴 저장 기록이다. 여정 분석과 개선안을 다시 쓰지 않는다. 합성 데이터, 공개 화면 관찰, UX 개선 가설을 한 관찰로 합치지 않는다.

## 1. 저장 결과

| 항목 | 값 |
| --- | --- |
| 페이지 제목 | MoviePick / 08. User Journey Map |
| 페이지 ID | `41fa44c2-2fe3-81ee-b306-c1e1eac7a83f` |
| URL | https://app.notion.com/p/41fa44c22fe381eeb306c1e1eac7a83f |
| 위치 | 비공개 초안. 부모 페이지는 지정하지 않았다. |
| 도구 | Notion MCP `notion-create-pages`, `notion-create-file-upload`, `notion-fetch`, `notion-update-page` |
| 확인 | 생성 직후 `notion-fetch`로 제목, 네 단계, 점수 표, 페르소나 멘션, 이미지 9장을 다시 읽었다. |

페이지에는 페르소나, 네 단계의 Doing, Thinking, Pain Point, Solution, 단계별 점수와 산정 근거, Playwright 화면 증거, 관련 문서 경로가 있다. `08 / USER JOURNEY MAP` 슬라이드는 만들지 않았다.

## 2. 페이지에 나눈 세 층

| 층 | 페이지에서의 표기 | 이번 페이지가 하지 않은 일 |
| --- | --- | --- |
| 합성 데이터 | 합성 인터뷰 기록, 설문 동의, 재구성 | I002를 현장 녹취나 유형 B 26명의 평균 감정으로 적지 않았다. |
| 실제 관찰 | 화면에서 확인, 응답에서 확인 | 응답 본문에만 있는 장르와 러닝타임을 화면 문구로 세지 않았다. |
| UX 개선 가설 | 가설 / 목표 예시, 제안, 검증 전 목표치 | 제안을 구현된 기능으로 적지 않았다. 눈금 5는 쓰지 않았다. |

감정 점수는 측정값이 없다. 합성 AS-IS는 I002 발화에 눈금을 대응시킨 가설이다. 화면 AS-IS는 과제 마찰 가설이다. 두 열은 평균하지 않았고, 한 감정 곡선으로 잇지 않았다. SQ-09–SQ-12는 인접 동의로만 병기했다.

| 단계 | 합성 AS-IS | 화면 AS-IS | 검증 전 목표치 |
| --- | --- | --- | --- |
| 1. 영화 탐색 | 2 가설 | 2 과제 마찰 가설 | 4 목표 예시 |
| 2. 검색 결과 확인 | 2 가설 | 2 과제 마찰 가설 | 4 목표 예시 |
| 3. 상세 정보 확인 | 2 가설 | 2 과제 마찰 가설 | 4 목표 예시 |
| 4. 관심 영화 저장 | 3 가설 예시, 신뢰 낮음 | 1 로그아웃 경로 한정 | 4 목표 예시 |

4단계 합성 3은 저장 직후 감정 문장이 없어 신뢰가 낮다. SQ-11의 3점과 숫자가 같을 뿐 환산값이 아니다. 4단계 화면 1은 로그아웃 경로에서 저장이 목록에 반영되지 않은 과제 마찰이다. 로그인한 이용자의 감정 1점이 아니다.

## 3. 단계별로 옮긴 내용

페르소나는 서지안이다. 이름과 만 나이는 가상 설정이다. 앵커는 S041 / I002, 유형 B 26/120이다. I007은 합치지 않았다. Notion의 기존 페이지 [MoviePick / 07. Persona](https://app.notion.com/p/41fa44c22fe381c88e9bef51ce71b817)를 멘션으로 연결했다.

| 단계 | Pain Point로 고른 문장 | Solution. 모두 제안 |
| --- | --- | --- |
| 1. 영화 탐색 | 조건으로 목록을 열지 못한 채 인기 카드에서 시작한다. 확정된 합성 불편 문장은 없다. | 장르 목록, 제외 조건 한 줄, 목록 종류별 상태 문구 |
| 2. 검색 결과 확인 | P1. 장르 목록을 오래 내려도 그 밤의 기분보다 인기 작품이 반복된다. 화면의 빈칸은 P1의 재현으로 부르지 않는다. | 건수와 0건, 포함 이유 한 줄, 다음 페이지 |
| 3. 상세 정보 확인 | P2. 포스터와 줄거리의 결이 달라 후보를 여러 번 바꾼다. 확신은 약하다. | 장르·러닝타임과 뷰포트 안 상세, 예고 유무, 유사 작품 |
| 4. 관심 영화 저장 | 확인한 경로에서 저장이 목록에 남지 않는다. P3, P4는 재방문에 남긴다. | 제목을 남긴 로그인 안내, 상세 안의 저장, 이유 한 줄 |

재방문은 다섯 번째 단계로 올리지 않았다. 제안 우선순위는 문서 11과 같다. 1순위는 상세를 뷰포트 안에 두고 응답의 장르·러닝타임을 라벨과 함께 표시하는 제안이다. 순위는 구현 확정이 아니다.

## 4. 연결한 화면 증거와 문서

Playwright가 2026-11-21에 저장한 파일 9장을 Notion 이미지로 올렸다. 원본은 [research/08_screenshots](08_screenshots)에 그대로 있다. 뷰포트 1440×900은 테스트 조건이다.

| 단계 | 파일 | 화면에서 본 것 |
| --- | --- | --- |
| 1. 영화 탐색 | [01_home.png](08_screenshots/01_home.png) | 인기 목록 19장. 장르·분위기·필터·정렬 0개. |
| 2. 검색 결과 확인 | [02_search_parasite.png](08_screenshots/02_search_parasite.png), [06_search_drama.png](08_screenshots/06_search_drama.png), [07_search_empty.png](08_screenshots/07_search_empty.png) | 4장, 20장, 0장이 모두 상태 `검색 완료`. |
| 3. 상세 정보 확인 | [03_detail_parasite.png](08_screenshots/03_detail_parasite.png), [08_detail_below_grid.png](08_screenshots/08_detail_below_grid.png) | 줄거리, 개봉일, 평점. 상세 제목이 뷰포트 아래. |
| 4. 관심 영화 저장 | [04_save_logged_out.png](08_screenshots/04_save_logged_out.png), [04b_login_required.png](08_screenshots/04b_login_required.png), [05_auth_empty.png](08_screenshots/05_auth_empty.png) | 로그아웃 저장은 목록에 늘지 않음. 계정은 만들지 않음. |

페이지에 적은 외부 주소는 다음과 같다.

- 공개 화면: https://moviepick-web.vercel.app/
- 페르소나: https://app.notion.com/p/41fa44c22fe381c88e9bef51ce71b817
- Figma `07 / PERSONA`: https://www.figma.com/design/EQDKMNij5zyhELswY1Mne8/261107---figma_tutor?node-id=2098-24
- 시트 `MoviePick_User_Journey`: https://docs.google.com/spreadsheets/d/1iQCc7aH4rHSpFdaWH8HEOp3BVIq_VToTSwauCs0U-XI/edit#gid=1545377464

저장소 마크다운은 웹 주소가 아니라 경로로 적었다. 처음 저장에서 밑줄이 있는 파일명이 잘못된 웹 링크로 바뀌어, 경로를 코드로 다시 적었다.

| 문서 | 경로 |
| --- | --- |
| 여정 분석 | [research/10_journey_analysis.md](10_journey_analysis.md) |
| 개선안 | [research/11_journey_solution.md](11_journey_solution.md) |
| 여정 계획 | [research/07_journey_plan.md](07_journey_plan.md) |
| 페르소나 정의 | [research/05_persona_definition.md](05_persona_definition.md) |
| Playwright 기록 | [research/08_playwright_journey.md](08_playwright_journey.md) |
| Firecrawl 기록 | [research/09_firecrawl_journey.md](09_firecrawl_journey.md) |

## 5. 이번 단계에서 하지 않은 일

- [research/01_research_plan.md](01_research_plan.md)부터 [research/11_journey_solution.md](11_journey_solution.md)까지의 수정
- 원본 CSV, Figma 프레임, 스프레드시트 탭의 수정
- 기존 Notion 페르소나 페이지의 수정
- 로그인 후 저장 성공, 즐겨찾기 목록, 재방문 화면의 확인
- 제안을 공개 화면에 구현하는 일
- `08 / USER JOURNEY MAP` 슬라이드
