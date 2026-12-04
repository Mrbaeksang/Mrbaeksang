<picture>
<source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="assets/terminal/classic-mobile-dark.png">
<source media="(prefers-color-scheme: light) and (max-width: 600px)" srcset="assets/terminal/classic-mobile-light.png">
<source media="(prefers-color-scheme: dark)" srcset="assets/terminal/classic-desktop-dark.png">
<source media="(prefers-color-scheme: light)" srcset="assets/terminal/classic-desktop-light.png">
<img src="assets/terminal/classic-desktop-light.png" width="100%" alt="백상현 — Full-stack AI Product Engineer.">
</picture>

# 백상현 · Sanghyeon Baek

[포트폴리오](https://baeksang.dev/work) · [개발 기록](https://baeksang.dev/notes) · [이메일](mailto:contact@baeksang.dev)

## 오픈소스

### [Skills](https://github.com/Mrbaeksang/skills)

AI에게 같은 설명을 반복하거나, 이미 있는 코드를 다시 만들게 하거나, 읽지 않을 보고서를 받는 일이 싫었습니다. 그래서 제가 Claude Code와 Codex에 일을 맡길 때 쓰는 기준을 플러그인으로 만들었습니다.

질문은 한 번에 모으고, 새로 짜기 전에 기존 코드가 어디서 쓰이는지부터 봅니다. 테스트가 초록색이어도 사용자가 하려던 일이 실제로 되는지 확인합니다. 남기는 기록도 다음 사람이 이어서 일하는 데 필요한 것만 남깁니다.

| 프로젝트 | 하는 일 |
| :--- | :--- |
| **[Korea Stock Analyzer MCP](https://github.com/Mrbaeksang/korea-stock-analyzer-mcp)** | 실제 DART 공시와 KRX 시세로 한국 상장사를 분석하는 원격 MCP 서버입니다. |
| **[My Site Template](https://github.com/Mrbaeksang/my-site-template)** | 코딩 없이 편집 모드에서 글과 사진을 바꿀 수 있는 Next.js 포트폴리오 템플릿입니다. |

## 개인 프로젝트

### 사주박사

사주박사는 처음에 네이티브 앱으로 만들었습니다. 운영하면서는 화면을 한 번 고칠 때마다 빌드와 심사까지 생각해야 했습니다. 상담이나 운세 화면은 자주 써보고 고치는 쪽이 더 중요하다고 판단해, 그 화면들을 WebView로 옮겼습니다.

상담 답변도 글만 보여주는 화면에서 바꿨습니다. AI가 설명에 필요한 원국·오행·대운을 고르면, 설명과 함께 해당 카드가 나옵니다.

[Google Play](https://play.google.com/store/apps/details?id=com.sajubaksa.android) · [개발·출시 사례](https://baeksang.dev/work/sajubaksa)

<details>
<summary>WebView 개편 화면과 상담 카드 구현</summary>

<p>
<img src="assets/screens/saju-webview-home.webp" width="37%" alt="WebView로 개편한 사주박사 홈 화면">
<img src="assets/screens/saju-webview-daily.webp" width="37%" alt="WebView로 개편한 사주박사 오늘의 운세 화면">
</p>

<sub>합성 프로필로 검증한 WebView 홈·운세 화면입니다. AI 상담 카드를 찍은 화면은 아닙니다.</sub>

AI는 보여줄 블록과 순서를 고르고, 앱은 서버가 계산한 값으로 정해진 UI를 그립니다. 모델이 차트의 값을 새로 만들어 넣는 구조는 아닙니다. 예를 들어 오행 설명이 필요하면 답변 안에 오행 분포를 보여주되, 확인된 차트가 없으면 카드 없이 글만 보여줍니다.

</details>

| 프로젝트 | 하는 일 |
| :--- | :--- |
| **[HWPX 한글 도우미](https://baeksang.dev/work/hwpx)** | 한글 문서를 작성·변환하고, 결과를 미리본 뒤 다운로드합니다. |
| **[baeksang.dev](https://baeksang.dev/work/baeksang-dev)** | 포트폴리오와 출처를 붙인 AI 뉴스레터입니다. |
| **[DeepCloak](https://baeksang.dev/work/deepcloak)** | 출처를 수집하고 근거를 확인하는 CLI 리서치 도구입니다. |

## 마드라스체크 · flow

- **OKR SaaS**: 목표 구조·권한 설계, 개발·배포·운영
- **flow MCP**: MCP 서버 개발부터 ChatGPT·Claude 커넥터 등록까지 담당
- **고객사 로컬 LLM**: 제한된 환경의 로컬 모델 연동과 코드단 하네스 구성

<details>
<summary>운영 지표와 작업 범위</summary>

- **OKR SaaS**: 기획을 제외한 설계·개발·배포·운영을 단독으로 맡았습니다. 90일 평균 활성 회사 **949곳**, 활성 사용자 **1,487명**입니다.
- **flow MCP**: 팀 프로젝트이며, 초기 **10~20%**였던 도구 호출 오류율을 **2% 이하**로 낮췄습니다.

</details>

## 기업 프로젝트 · 외주

- **[AskUp · Upstage](https://baeksang.dev/work/askup)**: 문서 기반 대화, 응답 스트리밍, 대화 기억
- **[Qnova](https://baeksang.dev/work/qnova)**: 교재 기반 학습자료 생성, 강사 검토·편집, PDF·DOCX 출력
- **[Timely AI MCP Hub](https://baeksang.dev/work/timely)**: MCP 도구 예약 실행, 진행 상태 알림, 실패 이력
- **[야무진마케팅](https://baeksang.dev/work/yamujin)**: 계약·캠페인 관리, 역할별 권한, 변경 이력
- **[빌트이엔씨](https://baeksang.dev/work/built)**: 프로젝트 등록, 기본 계약 정보, 변경 이력 관리

<details>
<summary>프로젝트에서 다룬 설계 문제</summary>

- **AskUp · Upstage**: 사용자 앱뿐 아니라 백엔드와 관리자 기능도 맡았습니다. 문서를 첨부한 대화가 이어질 때에도 응답을 스트리밍하고 대화 기억을 유지하는 흐름을 연결했습니다.
- **Qnova**: AI가 만든 학습자료를 바로 내보내지 않고, 강사가 내용을 확인하고 고친 뒤 필요한 형식으로 출력하도록 구성했습니다.
- **Timely AI MCP Hub**: 예약 등록과 실제 도구 실행을 나눴습니다. 실행 중에는 진행 상황을 보내고, 실패한 작업은 이후 이력에서 확인할 수 있게 했습니다.

</details>
