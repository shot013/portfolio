### 개발자 정원준입니다

Flutter 앱과 React 관리자 웹, NestJS API 서버, 데이터 수집까지 혼자 설계하고 만들어서 출시했고, 지금도 직접 운영하고 있습니다.

KBO 직관 앱(Flutter 앱, 수집 서버, 관리자 웹)을 혼자 만들면서 AI를 코드 자동완성 도구가 아니라 역할이 나뉜 팀으로 운영했습니다. 기획, 디자인, 리뷰, 개발을 각각 다른 AI 작업자에게 맡기고, 저는 기획안과 디자인 예상도, 운영 배포 세 지점에서만 직접 판단하고 승인했습니다. 이 방식이 흔들리지 않도록 작업 절차와 저장소 규칙, 코드 리뷰 기준을 문서로 만들어 AI가 매번 같은 기준으로 일하게 했고, 문제가 생길 때마다 그 규칙을 고쳐 왔습니다. 그 결과 약 3주 반 동안 PR 226건을 머지하고 앱을 여러 차례 스토어에 출시했으며, 기능 변경은 지라 티켓과 기획 문서로 추적할 수 있습니다.

## 직관 (doo kbo)

KBO 경기 일정과 결과, 순위, 선수 기록을 보고 내가 다녀온 경기를 기록할 수 있는 Android 앱입니다. 서버가 정해진 시간마다 KBO 데이터를 모아 두고, 앱과 관리자 웹은 그 데이터를 받아 씁니다. 궁금한 기록을 말로 물으면 파인튜닝한 로컬 LLM이 질문을 SQL로 바꿔, DB에서 찾은 답과 근거 표를 보여 줍니다.

[Google Play에서 보기](https://play.google.com/store/apps/details?id=com.kbo.app)

숫자는 2026년 12월 기준입니다.

| API | 테스트 | 배포 |
| --- | --- | --- |
| 62개 | 1,222개 (앱 481, 서버 624, 관리자 웹 117) | `main` 머지 시 GitHub Actions로 자동 배포 (앱은 Play 테스트 트랙까지) |

![앱과 관리자 웹, API 서버와 DB, 수집 모듈, GitHub Actions 배포 경로를 그린 전체 구조도](https://raw.githubusercontent.com/shot013/doo_kbo_scraping_server/main/docs/images/architecture.png)

### 사용자 현황과 마케팅

2026년 12월 28일 기준입니다.

12월 4일부터 이날까지 앱을 쓴 사용자는 19명입니다. 직접 만든 사용 지표에서 설치 하나를 사용자 한 명으로 센 숫자입니다. 개발용 빌드와 에뮬레이터, Google 자동 테스트 기기를 걸러내는 2.3.2 버전부터만 셌습니다.

12월 21일부터는 유튜브 쇼츠로 앱을 알리고 있습니다. 실제 앱 화면을 녹화한 30초 안쪽 영상에 AI 음성을 얹고, 직접 확인한 뒤 게시합니다. 처음에는 앱 사용법을 소개했고, 26일부터는 야구 퀴즈와 선수 기록 비교로 주제를 넓혔습니다. 25일에는 Google Play에 새 스크린샷과 앱 설명도 제출했습니다.

| 기간 | 사용자 | 하루 평균 이용자 |
| --- | --- | --- |
| 쇼츠를 올리기 전, 12월 4일부터 20일까지 (17일) | 6명 | 0.4명 |
| 쇼츠를 올린 뒤, 12월 21일부터 28일까지 (8일) | 14명 | 3.1명 |

한 명은 두 기간에 모두 앱을 써서 합계는 19명입니다. 하루 평균은 그날 앱을 연 사용자 수를 더해 전체 날짜로 나눈 값이고, 전체 25일로는 1.3명입니다. 쇼츠를 올린 뒤 사용자가 늘었지만 12월 20일의 3.0.0 출시와 시기가 겹쳐 모두 쇼츠의 효과로 보기는 어렵습니다. 유입 경로를 나눠 볼 수 있도록 유튜브 채널의 앱 링크는 추적 주소로 바꿔 두었습니다.

### AI 기록 질문

"올해 LG 홈런 상위 3명은?" 같은 질문에 답하는 기능으로, 모델 학습부터 서버와 앱 화면까지 직접 만들었습니다.

- Qwen2.5-Coder 7B를 직접 만든 질문과 SQL 쌍으로 파인튜닝해 맥북의 Ollama에서 돌립니다. 자체 시험 255문항의 정답률이 75%에서 93%로 올랐고, 그중 학습 데이터보다 먼저 써 둔 새 질문 51문항에서는 67%에서 80%로 올랐습니다.
- 모델이 쓴 SQL은 서버가 검사한 뒤, 허용한 표만 읽을 수 있는 읽기 전용 계정으로 2초 제한을 두고 실행합니다.
- 동작 방식과 시험 결과는 [서버 README](https://github.com/shot013/doo_kbo_scraping_server#기록-질문-llm-text-to-sql)에 있습니다.

### 저장소

| 저장소 | 역할 | 스택 |
| --- | --- | --- |
| [doo_kbo_app](https://github.com/shot013/doo_kbo_app) | Android 앱 (Google Play 출시, 3.0.0) | Flutter, Riverpod 3, go_router 17, dio |
| [doo_kbo_scraping_server](https://github.com/shot013/doo_kbo_scraping_server) | API 서버, KBO 데이터 수집, 기록 질문 | NestJS 11 (3계층), TypeORM, PostgreSQL 16, Ollama, Docker Compose, AWS EC2 |
| [doo_kbo_admin](https://github.com/shot013/doo_kbo_admin) | 관리자 웹 (지표 대시보드, 사용자 기록, 점검과 강제 업데이트 공지 관리) | React 19, TypeScript, Ant Design, TanStack Query |
| [doo_kbo_harness_kit](https://github.com/shot013/doo_kbo_harness_kit) | 세 저장소가 같이 쓰는 Claude Code 규칙, 훅, 스킬 | Claude Code, GitHub Actions |
