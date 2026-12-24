# Form Input & Validation Studio

폼 인풋의 **6가지 상태**(Default · Focus · Filled · Valid · Error · Disabled)를 상태 매트릭스로 나란히 비교하고, 대형 라이브 프리뷰에 직접 입력해 **실시간 유효성 검사**를 시험해 보며, 라벨 스타일·에러 모션·룩을 다듬어 **CSS · Tailwind · React TSX**로 내보내는 폼 인풋 & 유효성 검사 UX 컴포저입니다(2026-12-25 · Day 23).
외부 라이브러리·CDN·네트워크 요청이 전혀 없고, `index.html` 하나를 더블클릭해 `file://`로 열어도 그대로 동작합니다(Inter · JetBrains Mono 서브셋 인라인 내장).

## 핵심 기능

- **시나리오 프리셋 6종** (`1`–`6` 키)
  1. **Sign-In Email & Password** — `Work email`(형식 검사) + `Password`(8자 이상·강도 미터·보기 토글). 왼쪽 컨텍스트 칩: `2 fields · Email format · 8+ char password`
  2. **Checkout Card & Billing** — `Card number`(4-4-4-4 자동 포맷 + Luhn 검사) · `Expiry`(MM / YY 자동 포맷, 미래 날짜 검사) · `Security code`(3–4자리) + 주문 요약 인보이스(₩24,000 · Free · Total ₩24,000)
  3. **Profile Handle & Bio** — `Handle`(@ 아이콘·소문자/숫자/밑줄 3–20자, `acme.com/@handle` 링크 미리보기 실시간 동기화) + `Bio`(최대 160자, 선택 입력)
  4. **Team Invite Emails** — `Email addresses`(쉼표로 구분한 최대 5개 이메일 검증, `n / 5 invited` 칩 동기화) + `Personal note`(선택)
  5. **6-Digit OTP Verification** — `Verification code`(숫자 6자리만 허용·모노스페이스 자간, 6칸 OTP 도트 실시간 점등) + 만료 안내
  6. **Korean Local KRW/Phone** — `이름`(한글/영문 2–10자) · `휴대폰 번호`(010-1234-5678 자동 포맷, 01X 11자리 검사) · `후원 금액`(1,000원 이상, `250,000` 콤마 포맷 + `원` 접미사, `₩250,000` 금액 박스 동기화)
- **인터랙티브 라이브 스테이지 + 실시간 상태 전환**
  - 실제 `<input>`에 직접 입력하면 **Default → Focus → Filled(입력 중, 중립) → Valid(초록 체크) 또는 Error(블러/제출 시 메시지)** 로 전환되고, 하단 피드 바에 `Focus · Work email` / `Filled · Work email — keep typing` / `Valid · Work email ✓` / `Error · … — Enter a valid email address.` / `Submit blocked · 1 field needs attention` / `Submit · form valid ✓` 가 색상 톤(중립·성공·오류)과 함께 기록됩니다.
  - **제출 검증** — Enter 또는 `Sign in →` 버튼으로 모든 필드를 검사하고, 첫 번째 오류 필드로 포커스를 옮깁니다. 선택(optional) 필드(Bio · Personal note)는 비어 있어도 통과합니다.
  - **`✓ Fill valid`** — 모든 필드를 유효한 데모 값으로 채워 Valid 상태를 한 번에 확인 · **`↺ Replay error`**(`R`) — 대표 필드를 오류 값으로 되돌리고 에러 모션을 재생 · **`↺`** — 전체 초기화.
  - **상태 매트릭스 6칸** — 같은 대표 필드를 `Default · Focus · Filled · Valid · Error · Disabled` 스냅샷(`data-state` + 입력의 `data-demo`)으로 나란히 비교합니다. 값은 시나리오별 부분입력(`perry@comp` · `4242 4242` · `perry.l` …) → 유효값 → 오류값을 그대로 반영하고, 각 칸 아래에 실제 규칙(`placeholder · 1px border`, `ring 3px · accent-soft`, `typing… · neutral border`, `✓ check · good border`, `aria-invalid · error shake`, `aria-disabled · opacity .55`)을 모노로 표시합니다. 타일을 누르면 그 칸에서 에러 모션이 재생됩니다.
- **룩 6종** — **Stripe Clean**(화이트·미세 내부 섀도·#635bff) · **Linear Midnight**(다크 캔버스 #0b0c0f·#1a1c22 인풋·#5e6ad2) · **Vercel Crisp**(모노크롬 #111·그림자 없음) · **Soft Tint**(강조색을 섞은 파스텔 캔버스·틴트 보더·소프트 섀도) · **Neo-Brutal**(2px #111 보더 + `3px 3px 0 #111` 하드 섀도, 누르면 이동, 최소 보더 2px 강제) · **Editorial Paper**(세리프 본문·종이 캔버스 #f4eee2). 왼쪽 카드마다 룩 토큰으로 그린 미니 인풋 프리뷰가 있습니다.
- **라벨 스타일 3종**
  - **Top Label** — 인풋 위 고전 라벨(placeholder 표시)
  - **Floating Label** — 라벨이 필드 안 중앙에 있다가 포커스/값 입력 시 보더 위로 떠오름(`:has(.fi-input:focus)` · `:has(.fi-input:not(:placeholder-shown))`, 상태별 강조·성공·오류 색)
  - **Inset Label** — 보더 안쪽 상단에 작은 캡션 라벨(컨트롤 `padding-top`이 사이즈별로 조정)
- **에러 모션 2종 + reduced-motion 시뮬레이션**
  - **Error Shake** — 오류로 전환되는 순간 컨트롤이 좌우로 흔들리는 `@keyframes fi-shake`(0.42s)
  - **Smooth Expand** — 오류 메시지가 아래로 부드럽게 펼쳐지는 `@keyframes fi-expand`(0.3s)
  - **Simulate reduced motion** 토글 — `@media (prefers-reduced-motion: reduce)`와 같은 규칙을 스테이지 한정(`#fiStage[data-reduced="1"]`)으로 켜서 전환·에러 모션을 끕니다. 내보내는 CSS에는 실제 미디어쿼리로 들어갑니다.
- **컨트롤**
  - **Size** SM(38px) / MD(46px) / LG(54px) — 높이·패딩·글자·아이콘·제출 버튼·매트릭스가 함께 조정
  - **Radius 슬라이더 0–999** — 999 = Pill, 빠른 칩 `Sharp · 6 · 10 · 14 · Pill`
  - **Border width 슬라이더 1–3px** + 칩 `1px · 2px · 3px` (Neo-Brutal은 최소 2px)
  - **강조색 스와치 9종 + HEX 입력 + 컬러 피커** — 상대휘도로 버튼 잉크(`#111111`/`#ffffff`) 자동 대비, 룩을 바꾸면 룩의 기본 강조색으로 초기화
  - **Content(대표 필드 문구 편집)** — Label(28) · Placeholder(48) · Helper text(70) · Error message(70)가 라이브·매트릭스·내보내기에 즉시 반영, `↺ Restore scenario copy`로 복원
  - **Field Details 토글 6종** — Helper text · Character counter(`0/64`) · Password reveal(눈 아이콘) · Strength meter(4칸 바 + Too short/Weak/Fair/Good/Strong) · Required asterisk · Leading icon. Helper text를 꺼도 Error 메시지는 항상 표시됩니다.
- **단일 출처 내보내기 3탭** — 스테이지 라이브 CSS(`#fiStage` 스코프)와 CSS 탭·React 내보내기가 모두 `buildInputCSS(S, live)` 하나에서 나오며, 라이브 CSS에서 스코프 접두사와 reduced-motion 시뮬레이션 줄만 걷어내면 CSS 탭과 바이트 단위로 같습니다.
  - **CSS** — `:root` 토큰(`--fi-radius`, `--fi-bw`, `--fi-h/px/fs/ic/gap/lfs`, `--fi-font/mono/iw/lw/bwgt`, `--fi-canvas/surface/surface2/canvas-grad/canvas-size/ink/ink2/muted/ph/line/line-h/bg/bg-dis/accent/accent-ink/accent-soft/good/good-soft/bad/bad-soft/sh/sh-focus/sh-good/sh-bad/btn-*/lbl-bg/tr`), `.fi-form` · `.fi-field` · `.fi-label` · `.fi-req` · `.fi-control` · `.fi-input` · `.fi-lead` · `.fi-suffix` · `.fi-reveal` · `.fi-check` · `.fi-foot` · `.fi-msg` · `.fi-count` · `.fi-strength` · `.fi-submit`, `[data-state="focus|valid|error|disabled"]`, `[data-label]`(float/inset 규칙), `[data-mode="otp|amount"]`, `.is-err-anim` + `@keyframes fi-shake/fi-expand`, `@media (prefers-reduced-motion: reduce)`
  - **Tailwind** — `tailwind.config.js` `theme.extend`(색 `fi-*` 15종 · `borderRadius.fi` · `borderWidth.fi` · `fontFamily.fi/fi-serif/fi-mono` · `boxShadow.fi/fi-focus/fi-good/fi-bad/fi-btn` · `keyframes/animation fi-shake/fi-expand`) + 유틸리티로 다시 쓴 `FormField.tsx`(상태·라벨 스타일·reveal·카운터)
  - **React TSX** — `INPUT_CSS`(CSS 탭과 바이트 단위 동일) · `FORM` · `FIELDS`(현재 시나리오 필드 + 편집 문구 + 데모 값) · `formatValue` · `validateValue` · `strengthOf` · `Glyph` · `FormField` · `ValidationForm`(입력·포커스·블러·제출 상태 관리, `is-err-anim` 자동 적용)
  - 원클릭 복사(`C`) + `input.css` / `input.tailwind.tsx` / `FormField.tsx` 다운로드
- **내 프리셋** — 이름을 붙여 최대 12개 저장·적용·삭제(`localStorage`). 모든 컨트롤·문구·토글과 테마는 새로고침 후 복원되며 손상된 저장값은 범위로 클램프됩니다.
- **스튜디오 UI** — 라이트/다크 테마(`data-theme`를 `<html>`에도 적용), 1600×1028 3열(300 / 가변 / 344)에서 좌우 레일 내부 스크롤 없음 + 스테이지 스크롤 없음, ≤1180px 세로 흐름(스테이지 상단 86vh + 레일 2열), ≤760px 1열·카드 단일 컬럼, ≤560px 스테이지는 내부 스크롤 대신 페이지 흐름. 가로 오버플로 0.

## 단축키

| 키 | 동작 |
| --- | --- |
| `1`–`6` | 시나리오 적용 |
| `R` | 에러 상태·모션 재생(Replay error) |
| `T` | 라이트 / 다크 테마 |
| `C` | 현재 코드 탭 복사 |

> 입력 필드(라이브 인풋·문구 편집·HEX·프리셋 이름·슬라이더)에 포커스가 있을 때는 `1–6`·`R`·`T`·`C` 단축키가 입력을 방해하지 않습니다.

## 실행

```bash
cd dailyapp/apps/2026-12-25-form-input-studio
open index.html          # 또는 python3 -m http.server 8000
```

빌드 과정이 없습니다. 인터넷에 연결되지 않은 상태에서도 동작합니다.

## 대표 스크린샷

`preview.png` (3200×2056 · DPR 2) — **Sign-In Email & Password · Stripe Clean · Floating Label · Error Shake · MD · r10 · Fill valid** 상태.

## 검증

Playwright Chromium으로 1600×1028 · 1024×900 · 390×844 및 28개 폭 스윕(1600→320)을 확인했습니다.

- 가로 오버플로 0, 콘솔·페이지 에러 0, **외부 요청 0**(`file://` 동작), 내장 폰트(Inter·JetBrains Mono) 활성, 1600×1028에서 좌우 레일 내부 스크롤 0(974=974) · 스테이지 스크롤 0(868=868) · 시나리오 6종 모두 스테이지 스크롤 0
- **235개 자동 체크 전부 통과** — 기본 상태·기본 렌더(시나리오 6·룩 6·라벨 3·에러 모션 2·토글 6·매트릭스 6칸), 라이브 상태 전환(Default→Focus→Filled→Error→Valid, 제출 차단/성공, Fill valid/Reset/Replay, `R`/`C`/`T`/`1–6` 단축키), 비밀번호 강도 4단계·보기 토글, 카드 Luhn·MM/YY·CVC, 핸들 링크 미리보기, 초대 이메일 개수 검증, OTP 숫자 필터·도트, 한국어 이름/휴대폰/금액 포맷, 룩 6종 토큰·캔버스·브루탈 2px 바닥·페이퍼 세리프, 라벨 스타일 3종의 실제 좌표/패딩/CSS 규칙, 에러 모션 2종의 `animation-name`과 reduced-motion 시뮬레이션(`none`·`0s`), 사이즈 38/46/54px, radius 0/22/999, border 1–3px, 강조색 스와치·HEX·컬러피커·휘도 잉크, 토글 6종, 문구 편집·복원, CSS/React 단일 출처 동치(`buildInputCSS(S,true)` → 스코프 제거 시 CSS 탭과 동일)·`INPUT_CSS` 바이트 일치·브레이스 균형·정의된 변수만 참조, 클립보드 복사·3종 다운로드 파일명/내용 일치, 프리셋 저장/적용/새로고침 복원/삭제·손상 JSON 클램프, 테마 토글·영속, 1024·390 반응형
