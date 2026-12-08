<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="assets/terminal/classic-mobile-dark.png">
  <source media="(prefers-color-scheme: light) and (max-width: 600px)" srcset="assets/terminal/classic-mobile-light.png">
  <source media="(prefers-color-scheme: dark)" srcset="assets/terminal/classic-desktop-dark.png">
  <img src="assets/terminal/classic-desktop-light.png" width="100%" alt="백상현의 ASCII 초상과 개발 환경을 담은 터미널 배너">
</picture>

# 백상현 · Sanghyeon Baek

**Full-stack AI Product Engineer** · 업무 에이전트·MCP · 기업 의뢰 제품 개발 · 오픈소스

[포트폴리오](https://baeksang.dev/work) · [개발 기록](https://baeksang.dev/notes) · [이메일](mailto:contact@baeksang.dev)

## 마드라스체크

### 리패턴

업무 에이전트의 도구 실행·승인 흐름과 모바일 출처 탐색을 개발했습니다.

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

## 제품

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

| 프로젝트 | 하는 일 |
| --- | --- |
| **[My Site Template](https://github.com/Mrbaeksang/my-site-template)** · **96★** | 화면에서 직접 글과 사진을 고치는 포트폴리오 템플릿 |
| **[DeepCloak](https://github.com/Mrbaeksang/deepcloak)** · **62★** | 출처별 수집 결과와 누락 사유를 남기는 리서치 CLI·MCP |
| **[Korea Stock Analyzer MCP](https://github.com/Mrbaeksang/korea-stock-analyzer-mcp)** · **26★** | DART 공시·KRX 시세를 조회하고 분석 가정을 함께 보여주는 MCP |

**[Skills](https://github.com/Mrbaeksang/skills)** — 제가 Codex와 Claude Code에서 쓰는 명세·구현·검증 플러그인입니다. 사용자가 요청한 조작에서 결과가 실제로 바뀌었는지 확인하는 절차를 담았습니다. [설치](https://github.com/Mrbaeksang/skills#설치) · [검증 사례](https://github.com/Mrbaeksang/skills/pull/81)

## 강의

**기업 강의 10회 이상**

<sub>GitHub Stars · 2026.12.08 확인</sub>
