<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="assets/terminal/classic-mobile-dark.png">
  <source media="(prefers-color-scheme: light) and (max-width: 600px)" srcset="assets/terminal/classic-mobile-light.png">
  <source media="(prefers-color-scheme: dark)" srcset="assets/terminal/classic-desktop-dark.png">
  <img src="assets/terminal/classic-desktop-light.png" width="100%" alt="백상현의 ASCII 초상과 개발 환경을 담은 터미널 배너">
</picture>

# 백상현 · Sanghyeon Baek

**Full-stack AI Product Engineer**

업무에 쓰는 AI 에이전트와 웹·모바일 서비스를 만듭니다. 새 기능을 넣을 때 기존 사용자가 하던 일을 계속할 수 있는지 확인합니다.

- **Flow MCP**에서 ChatGPT와 Claude로 플로우에 글을 쓸 때 파일을 먼저 올리고 글에 연결하도록 바꿨습니다. 이미 쓰던 봇은 예전 방식으로도 파일을 첨부할 수 있습니다.
- **AskUp**에서 응답 한 줄이 여러 조각으로 나뉘면 JSON을 읽지 못했습니다. 한 줄이 완성될 때까지 모은 뒤 변환하도록 고쳤습니다.

[포트폴리오](https://baeksang.dev/work) · [개발 기록](https://baeksang.dev/notes) · [이메일](mailto:contact@baeksang.dev)

## 마드라스체크

### 리패턴

리패턴은 대화에서 플로우의 글과 업무를 다루는 AI 에이전트입니다. “업무로 등록해 줘”라는 요청에 AI가 답만 하고 확인 화면을 띄우지 않던 문제를 재현했습니다.

도구를 호출하기 전에 확인을 받으라는 설명과 도구를 호출해야 확인 화면이 열리는 앱의 동작이 충돌했습니다. 모델이 등록할 내용을 넘기면 앱이 미리보기를 보여주고 사용자 승인을 받아 실행하도록 기존 흐름을 개선했습니다. 모바일에서는 답변의 출처를 찾아가는 화면을 개발했습니다.

### MCP 커넥터

팀에서 MCP 서버 개발과 [ChatGPT·Claude 공식 커넥터 등록](https://support.flow.team/ko/flow/mcp-integration)을 맡았습니다. 대화에서 글·댓글·업무를 만들 때 파일을 함께 붙이는 흐름을 개발했습니다.

<details>
<summary>첨부 방식을 바꾸면서 기존 자동화를 어떻게 유지했나</summary>

- **새 연결** · 도구 목록에서 직접 Base64 입력을 안내하던 방식을 업로드 URL·토큰 방식으로 바꿨습니다. 파일을 먼저 올리고, 글·댓글·업무에는 토큰으로 연결합니다.
- **기존 연결** · Base64로 첨부하는 예약 스크립트와 봇은 그대로 작동하도록 기존 요청 경로를 유지했습니다.
- **확인** · 릴리스 환경에서 새 도구 목록과 기존 직접 첨부를 확인했습니다. 기존 방식으로 등록한 첨부는 내려받은 파일이 원본과 일치했습니다.
</details>

### OKR SaaS

목표·핵심 결과와 권한을 관리하는 SaaS의 **설계·개발·배포·운영**을 맡았습니다. 기획 범위를 제품으로 구현하고 운영 중 고객 피드백을 반영했습니다.

## 직접 만들어 쓰는 제품

### 나의 비서 · 개인 PC와 연결한 AI 에이전트

밖에서 휴대폰으로 집 PC의 파일을 찾거나 로그인된 브라우저로 웹 작업을 하고 싶었습니다. Android 앱에서 요청하면 Go 서버를 통해 PC에서 셸 명령, 파일 읽기·쓰기, 브라우저 조작을 실행하도록 만들었습니다.

로그인이 필요할 때는 비서가 입력 화면을 찾고 제가 휴대폰에서 필요한 값을 입력합니다. 휴대폰에서 웹 조회를 요청해 PC 브라우저로 찾은 결과를 다시 받는 흐름을 확인했습니다.

### 출시·운영 중인 서비스

- **[사주박사](https://baeksang.dev/work/sajubaksa)** — AI 상담·운세 서비스. 웹·모바일·백엔드를 개발하고 [Google Play](https://play.google.com/store/apps/details?id=com.sajubaksa.android)와 토스 미니앱에 출시했습니다.
  <details>
  <summary>상담 카드에서 모델과 앱이 각각 맡는 일</summary>

  - 자주 바꾸는 상담과 운세 화면을 WebView로 옮겼습니다.
  - AI는 설명에 필요한 카드의 종류와 순서를 고릅니다. 앱은 서버에서 계산한 값으로 카드를 그리고, 계산 결과가 없으면 텍스트로 답합니다.
  </details>
- **[HWPX 한글 도우미](https://baeksang.dev/work/hwpx)** — 참고자료를 첨부하고 기존 양식으로 한글 문서를 작성·미리보기·다운로드하는 서비스입니다.
- **[baeksang.dev](https://baeksang.dev/daily)** — AI·개발 뉴스 다이제스트. 수집부터 중복 제거, 편집, 발행까지 자동화했습니다.

## 기업 의뢰

- **[AskUp · Upstage](https://baeksang.dev/work/askup)** — 사용자 앱·백엔드·관리자 화면 단독 개발. 문서가 첨부된 대화의 스트리밍과 대화 기록을 연결했습니다.
- **[Qnova](https://baeksang.dev/work/qnova)** — 웹·백엔드 단독 개발. 교재에서 학습자료를 만들고 강사가 검토·편집한 뒤 PDF·DOCX로 내보내는 서비스를 구현했습니다.
  <details>
  <summary>브라우저가 닫혀도 학습자료 생성을 이어가도록 설계</summary>

  - 생성 요청에 작업 ID를 즉시 돌려주고, 백그라운드에서 진행률과 결과를 DB에 저장하도록 바꿨습니다.
  - 브라우저가 끊겨도 서버의 작업은 이어지고, 다시 접속한 사용자는 같은 작업의 결과를 조회할 수 있습니다.
  </details>
- **[Timely AI MCP Hub](https://baeksang.dev/work/timely)** — 병렬 도구 호출, 예약 실행, 진행 상태와 결과 알림을 설계·개발해 소스를 전달했습니다.
- **[야무진마케팅](https://baeksang.dev/work/yamujin)** — 업체·캠페인·외주 발주를 연결하는 업무관리 시스템을 단독 개발했습니다.

## 공개 코드

- **[DeepCloak](https://github.com/Mrbaeksang/deepcloak)** — 조사 보고서에서 출처와 수집하지 못한 이유를 확인할 수 있는 CLI·MCP입니다.
- **[Skills](https://github.com/Mrbaeksang/skills)** — Claude Code와 Codex에서 요구사항 정리부터 구현과 검증까지 반복해서 쓰는 절차를 묶었습니다. [예약 가능 여부만 물었을 때 실제 예약이 생기지 않는지 확인한 사례](https://github.com/Mrbaeksang/skills/pull/81)
- **[Korea Stock Analyzer MCP](https://github.com/Mrbaeksang/korea-stock-analyzer-mcp)** — 국내 주식 분석에 사용한 공시, 시세, 평가 가정을 함께 보여줍니다.
- **[My Site Template](https://github.com/Mrbaeksang/my-site-template)** — 코드에 익숙하지 않아도 화면에서 직접 글과 사진을 바꾸는 포트폴리오 템플릿입니다.

## 강의와 코칭

AI 실무 강의·코칭 **17회**. 기업 실무자와 업무 자료로 초안을 만들고 결과를 검토하는 과정을 실습했습니다. 소그룹 업무 자동화 개발을 코칭하고 공공기관 AI 프로젝트의 자료 선정과 담당자 검토 절차를 자문했습니다.

## 수상과 선정

- 2026 국가AI대상 서울특별시장상 · 플로우 리패턴 팀 수상
- Upstage Solar Agent Partner Program Stage 1 선정 · 2026
- AI TOP 100 Finalist · 2025
