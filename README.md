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

### Skills

**Claude Code·Codex 플러그인.** 요구사항 정리, 기존 구현 재사용, 동작 검증을 각각 호출할 수 있는 스킬로 만들었습니다.

[소스 코드](https://github.com/Mrbaeksang/skills) · [설치](https://github.com/Mrbaeksang/skills#설치) · [합성 UI 검증 기록](https://github.com/Mrbaeksang/skills/pull/80)

| 프로젝트 | 하는 일 |
| :--- | :--- |
| **[Korea Stock Analyzer MCP](https://github.com/Mrbaeksang/korea-stock-analyzer-mcp)** | 실제 DART 공시와 KRX 시세로 한국 상장사를 분석하는 원격 MCP 서버입니다. |
| **[My Site Template](https://github.com/Mrbaeksang/my-site-template)** | 코딩 없이 편집 모드에서 글과 사진을 바꿀 수 있는 Next.js 포트폴리오 템플릿입니다. |

## 개인 프로젝트

### 사주박사

- 캐릭터와 대화하며 사주·운세·타로를 보는 개인 프로젝트입니다. Google Play와 토스 앱인토스에 출시했습니다.
- 상담·운세 화면을 WebView 기반으로 옮기고, 홈과 운세 결과 화면을 재구성했습니다.
- **생성형 UI**: AI가 답변에 필요한 사주 원국·오행 분포·대운 블록을 고르면 앱이 해당 내용을 카드로 그립니다. 차트의 값은 서버 계산 결과를 사용합니다.

[Google Play](https://play.google.com/store/apps/details?id=com.sajubaksa.android) · [개발·출시 사례](https://baeksang.dev/work/sajubaksa)

<details>
<summary>개편한 WebView 화면 보기</summary>

<p>
<img src="assets/screens/saju-webview-home.webp" width="37%" alt="개편한 사주박사 WebView 홈 화면">
<img src="assets/screens/saju-webview-daily.webp" width="37%" alt="개편한 사주박사 WebView 오늘의 운세 결과">
</p>

<sub>합성 프로필로 렌더링한 WebView 홈·운세 화면입니다. 앱스토어 배포 버전이나 AI 상담 카드 캡처는 아닙니다.</sub>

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
<summary>담당 범위 자세히 보기</summary>

- **OKR SaaS**: 기획을 제외하고 목표의 구조와 접근 권한부터 개발·배포·운영까지 단독으로 맡았습니다.
- **flow MCP**: 팀 프로젝트에서 MCP 서버 개발과 ChatGPT·Claude 커넥터 등록을 담당했습니다.
- **고객사 로컬 LLM**: 외부 AI API 사용이 제한된 환경에서 모델을 연결하고 애플리케이션에서 호출할 수 있게 구성했습니다.

</details>

## 기업 프로젝트 · 외주

- **[AskUp · Upstage](https://baeksang.dev/work/askup)**: 문서 기반 대화, 응답 스트리밍, 대화 기억
- **[Qnova](https://baeksang.dev/work/qnova)**: 교재 기반 학습자료 생성, 강사 검토·편집, PDF·DOCX 출력
- **[Timely AI MCP Hub](https://baeksang.dev/work/timely)**: MCP 도구 예약 실행, 진행 상태 알림, 실패 이력
- **[야무진마케팅](https://baeksang.dev/work/yamujin)**: 계약·캠페인 관리, 역할별 권한, 변경 이력
- **[빌트이엔씨](https://baeksang.dev/work/built)**: 프로젝트 등록, 기본 계약 정보, 변경 이력 관리

<details>
<summary>담당 범위 자세히 보기</summary>

- **AskUp · Upstage**: 사용자 앱·백엔드·관리자 기능을 개발하고 문서 처리, 응답 스트리밍, 대화 기억을 연결했습니다.
- **Qnova**: 교재 업로드부터 AI 자료 생성, 강사 검토·수정, 파일 출력까지 웹·백엔드를 개발했습니다.
- **Timely AI MCP Hub**: 예약과 실행을 구분하고, 진행 상황과 실패 이력을 확인할 수 있게 구현했습니다.
- **야무진마케팅**: 업체·캠페인 관리와 외주 발주서 생성, 역할별 권한과 변경 이력을 구현했습니다.
- **빌트이엔씨**: 프로젝트 등록과 기본 계약 정보 및 변경 이력 관리 기능을 개발하고 있습니다.

</details>
