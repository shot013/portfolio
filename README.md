### 풀스택 개발자 정원준입니다

Flutter 앱과 React 관리자 웹, NestJS API 서버, 데이터 수집까지 혼자 설계하고 만들어서 출시했고, 지금도 직접 운영하고 있습니다.

## 직관 (doo kbo)

KBO 경기 일정과 결과, 순위, 선수 기록을 보고 내가 다녀온 경기를 기록할 수 있는 Android 앱입니다. 서버가 정해진 시간마다 KBO 데이터를 모아 두고, 앱과 관리자 웹은 그 데이터를 받아 씁니다.

[Google Play에서 보기](https://play.google.com/store/apps/details?id=com.kbo.app)

숫자는 2026년 12월 기준입니다.

| API | 테스트 | 배포 |
| --- | --- | --- |
| 56개 | 767개 (앱 270, 서버 409, 관리자 웹 88) | `main` 머지 시 GitHub Actions로 자동 배포 (앱은 Play 테스트 트랙까지) |

![앱과 관리자 웹, API 서버와 DB, 수집 모듈, GitHub Actions 배포 경로를 그린 전체 구조도](https://raw.githubusercontent.com/shot013/doo_kbo_scraping_server/main/docs/images/architecture.png)

| 저장소 | 역할 | 스택 |
| --- | --- | --- |
| [doo_kbo_app](https://github.com/shot013/doo_kbo_app) | Android 앱 (Google Play 출시) | Flutter, Riverpod 3, go_router 17, dio |
| [doo_kbo_scraping_server](https://github.com/shot013/doo_kbo_scraping_server) | API 서버, KBO 데이터 수집 | NestJS 11 (3계층), TypeORM, PostgreSQL 16, Docker Compose, AWS EC2 |
| [doo_kbo_admin](https://github.com/shot013/doo_kbo_admin) | 관리자 웹 (지표 대시보드, 점검과 강제 업데이트 공지 관리) | React 19, TypeScript, Ant Design, TanStack Query |
| [doo_kbo_harness_kit](https://github.com/shot013/doo_kbo_harness_kit) | 세 저장소가 같이 쓰는 Claude Code 규칙, 훅, 스킬 | Claude Code, GitHub Actions |
