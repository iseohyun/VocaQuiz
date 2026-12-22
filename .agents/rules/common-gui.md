# Common GUI 동기화 기록

> 원본: https://iseohyun.com/#/sh-standard/webapp-common-gui/rules/changes.md (계열: `…/series/quizquiz/rules/changes.md`)
> 이 파일은 `common-gui-sync` 절차가 고친다. 「확인한 판」 · 「계열 판」 뒤에 나온 항목과 「보류」 항목만 다음에 묻는다.

- 확인한 판: v0.7.0 (2026-12-21) — 그 전 v0.5.4 (2026-11-18, 기록을 처음 만든 날의 기준값)
- 화면 틀: 쓰지 않음 (자체 모드 카드·모달 화면. 화면 틀에 딸린 항목은 「해당 없음」이 기본)
- 계열: QuizQuiz 계열
- 계열 판: v0.3.0 (2026-12-21) — 그 전 v0.2.0 (2026-11-19)
- 앱의 표시: `index.html`의 `window.QUIZAPP_GUI_VERSION = "v0.3.0"`(도움말 맨 아래 「QuizQuiz 계열」 줄)
- VocaQuiz 는 CountryQuiz `2957371`(2026-11-19, v0.2.0 적용 상태)을 복사해 만들었다. 아래 결정은 CountryQuiz 에서 그대로 이어 받았다.

## Common 항목

| 항목 ID | 판 | 결정 | 날짜 | 메모 |
| :--- | :--- | :--- | :--- | :--- |
| auto-manual-version-sync | 다음 판(미정) | 적용 | 2026-12-22 | 유휴 시점 항상 자동 업데이트 + 도움말 버전 박스 클릭 수동 맞춤 (components/update-checker.js, main.js) |
| byos-data-standard | 다음 판(미정) | 적용 | 2026-12-22 | components/byos-core.js, components/byos-deck-store.js로 BYOS 로컬 IndexedDB + 서버 기본 정보 병렬 연동 |
| share-sheet-owner-and-mode | 다음 판(미정) | 적용 | 2026-12-22 | components/deck-studio-ui.js 공유 서랍(원본 사용자 · 업링크 새로고침/끊기 · 링크/파일복사 · 100% 폭 공유/취소) |
| series | v0.7.0 | 적용 | 2026-12-21 | 옛 계열 기록 `quizapp-common-gui.md`를 이 파일의 「계열」 · 「계열 판」 줄과 「계열 항목」 표로 합치고 지움. 도움말의 판 줄 이름 · 코드 주석을 QuizQuiz 계열로 |
| screen-axis | v0.7.0 | 해당 없음 | 2026-12-21 | 화면 틀(레일 · 패널) 없음 |
| shared-files | v0.7.0 | 보류 | 2026-12-21 | tokens.css는 쓰지 않음(퀴즈 앱은 자체 색 · 테마 체계(계열 accent-color). Common 토큰 · 테마로 옮기는 일은 따로 정함). 역할 아이콘 짝 `icon-roles.json`만 받음 |
| icon-roles | v0.7.0 | 적용 | 2026-12-21 | `icon-roles.json` 복사. 로그인 · 설정 아이콘은 이미 맞음(적합성 검사에 어긋남 없음) |
| check-app | v0.7.0 | 적용 | 2026-12-21 | 동기화 때 `check-app.mjs`로 확인(배포 단계에는 아직 안 넣음) |
| rail-icon-only | v0.6.7 | 해당 없음 | 2026-12-21 | 화면 틀(레일 · 패널) 없음 |
| docs-standard | v0.6.6 | 보류 | 2026-12-21 | 이번엔 계열 구조 동기화만(plans와 같게) |
| theme-icon | v0.6.5 | 보류 | 2026-12-21 | 퀴즈 앱은 자체 색 · 테마 체계(계열 accent-color). Common 토큰 · 테마로 옮기는 일은 따로 정함 |
| toast | v0.6.5 | 보류 | 2026-12-21 | 다음 동기화에서 |
| narrow-no-box | v0.6.5 | 보류 | 2026-12-21 | 다음 동기화에서 |
| report-card-narrow | v0.6.5 | 해당 없음 | 2026-12-21 | 슬라이드 · 보고서 · 읽어 주기 없음 |
| theme-set-2 | v0.6.4 | 보류 | 2026-12-21 | 퀴즈 앱은 자체 색 · 테마 체계(계열 accent-color). Common 토큰 · 테마로 옮기는 일은 따로 정함 |
| custom-theme | v0.6.4 | 보류 | 2026-12-21 | 퀴즈 앱은 자체 색 · 테마 체계(계열 accent-color). Common 토큰 · 테마로 옮기는 일은 따로 정함 |
| alert-dark | v0.6.4 | 보류 | 2026-12-21 | 퀴즈 앱은 자체 색 · 테마 체계(계열 accent-color). Common 토큰 · 테마로 옮기는 일은 따로 정함 |
| sea-pick | v0.6.4 | 해당 없음 | 2026-12-21 | 지도 · 일정 화면 없음 |
| map-sea | v0.6.4 | 해당 없음 | 2026-12-21 | 지도 · 일정 화면 없음 |
| map-alert | v0.6.4 | 해당 없음 | 2026-12-21 | 지도 · 일정 화면 없음 |
| map-bg | v0.6.4 | 해당 없음 | 2026-12-21 | 지도 · 일정 화면 없음 |
| map-data | v0.6.4 | 해당 없음 | 2026-12-21 | 지도 · 일정 화면 없음 |
| map-source | v0.6.4 | 해당 없음 | 2026-12-21 | 지도 · 일정 화면 없음 |
| map-download | v0.6.4 | 해당 없음 | 2026-12-21 | 지도 · 일정 화면 없음 |
| map-prefetch-setting | v0.6.4 | 해당 없음 | 2026-12-21 | 지도 · 일정 화면 없음 |
| map-edge | v0.6.4 | 해당 없음 | 2026-12-21 | 지도 · 일정 화면 없음 |
| icon-change | v0.6.3 | 보류 | 2026-12-21 | 아이콘을 바꿀 때 다시 봄 |
| system-bars | v0.6.2 | 보류 | 2026-12-21 | 계열 `system-bar-white`(흰 시스템 바)와 함께 다음에 봄 |
| cue-circle | v0.6.1 | 해당 없음 | 2026-12-21 | 슬라이드 · 보고서 · 읽어 주기 없음 |
| sentence-dblclick | v0.6.1 | 해당 없음 | 2026-12-21 | 슬라이드 · 보고서 · 읽어 주기 없음 |
| container-breakpoints | v0.6.0 | 해당 없음 | 2026-12-21 | 화면 틀(레일 · 패널) 없음 |
| overview-screen | v0.6.0 | 해당 없음 | 2026-12-21 | 지도 · 일정 화면 없음 |
| schedule-layers | v0.6.0 | 해당 없음 | 2026-12-21 | 지도 · 일정 화면 없음 |
| year-view | v0.6.0 | 해당 없음 | 2026-12-21 | 지도 · 일정 화면 없음 |
| map-zoom-pan | v0.6.0 | 해당 없음 | 2026-12-21 | 지도 · 일정 화면 없음 |
| map-edge-drawing | v0.6.0 | 해당 없음 | 2026-12-21 | 지도 · 일정 화면 없음 |
| map-tiles-prefetch | v0.6.0 | 해당 없음 | 2026-12-21 | 지도 · 일정 화면 없음 |
| map-offline | v0.6.0 | 해당 없음 | 2026-12-21 | 지도 · 일정 화면 없음 |
| map-pin | v0.6.0 | 해당 없음 | 2026-12-21 | 지도 · 일정 화면 없음 |
| autoplay-scroll-end | v0.5.9 | 해당 없음 | 2026-12-21 | 슬라이드 · 보고서 · 읽어 주기 없음 |
| item-cards | v0.5.9 | 해당 없음 | 2026-12-21 | 슬라이드 · 보고서 · 읽어 주기 없음 |
| native-overlays | v0.5.9 | 해당 없음 | 2026-12-21 | 슬라이드 · 보고서 · 읽어 주기 없음 |
| slides-palette | v0.5.9 | 해당 없음 | 2026-12-21 | 슬라이드 · 보고서 · 읽어 주기 없음 |
| slide-rate-keys | v0.5.8 | 해당 없음 | 2026-12-21 | 슬라이드 · 보고서 · 읽어 주기 없음 |
| speech-words | v0.5.8 | 해당 없음 | 2026-12-21 | 슬라이드 · 보고서 · 읽어 주기 없음 |
| caption-lines | v0.5.7 | 해당 없음 | 2026-12-21 | 슬라이드 · 보고서 · 읽어 주기 없음 |
| slide-keys | v0.5.6 | 해당 없음 | 2026-12-21 | 슬라이드 · 보고서 · 읽어 주기 없음 |
| report | v0.5.5 | 해당 없음 | 2026-12-21 | 슬라이드 · 보고서 · 읽어 주기 없음 |
| image-viewer | v0.5.5 | 보류 | 2026-12-21 | 그림 크게 보기가 있는지 다음에 봄 |
| install | v0.5.6 | 적용 | 2026-11-18 | 판을 거치지 않고 먼저 가져옴. 매니페스트·아이콘 3종 |
| update-notice | v0.5.6 | 적용 | 2026-11-18 | 판을 거치지 않고 먼저 가져옴. `components/update-checker.js` |
| push | v0.5.7 | 적용 | 2026-11-18 | 이 앱에서 만든 규칙. `components/notification-handler.js`, `firebase-messaging-sw.js`, `functions/index.js` |

## 계열 항목

| 항목 ID | 판 | 결정 | 날짜 | 메모 |
| :--- | :--- | :--- | :--- | :--- |
| quiz-auto-manual-update | 다음 판(미정) | 적용 | 2026-12-22 | 유휴 시점 자동 맞춤(항상 적용) + 도움말 .app-version-box 클릭 수동 맞춤 |
| quiz-byos-parallel | 다음 판(미정) | 적용 | 2026-12-22 | 커스텀 문제집 제작·공유 스튜디오(deck-studio-ui.js), 불변 UUID 추적, #s/q/·#s/z/·#s/gd/·#s/url/ 수신 |
| series-quizquiz | v0.3.0 | 적용 | 2026-12-21 | Common `series`와 함께. 도움말 맨 아래 판 줄 이름을 「QuizQuiz 계열」로, `window.QUIZAPP_GUI_VERSION`을 v0.3.0으로 |
| quiz-base | v0.1.0 | 적용 | 2026-11-19 | CountryQuiz 복사로 시작 |
| firebase-shared | v0.1.0 | 적용 | 2026-11-19 | quizquiz-quiz, vocaquiz_* 순위·voca_hints |
| legacy-users | v0.1.0 | 해당 없음 | 2026-11-19 | 새 앱이라 이어 받을 옛 프로젝트 기록이 없음 |
| season-stage | v0.2.0 | 적용 | 2026-11-19 | 복사할 때 함께 들어옴 |
| guest-ranking | v0.2.0 | 적용 | 2026-11-19 | QuizQuiz `firestore.rules`의 vocaquiz_* 도 본인 uid만(배포는 따로) |
| accent-color | v0.2.0 | 적용 | 2026-11-19 | 기기 값 `VOCAQUIZ_ACCENT` |
| combo-record | v0.2.0 | 적용 | 2026-11-19 | 필드 `vocaquizCombo`, `vocaquizMaxCombo` |
| review-always | v0.2.0 | 적용 | 2026-11-19 | |
| notify-throttle | v0.2.0 | 적용 | 2026-11-19 | QuizQuiz 발송 함수에서 이미 적용(앱은 할 일 없음) |
| combo | v0.2.0 | 적용 | 2026-11-19 | |
| install-sister | v0.2.0 | 적용 | 2026-11-19 | 자매품 링크는 CharQuiz 처럼 도움말 맨 위(quiz_apps DB) |
| help-version | v0.2.0 | 적용 | 2026-11-19 | |
| system-bar-white | v0.2.0 | 적용 | 2026-11-19 | |
