# Button & Micro-Interaction Studio

버튼의 **6가지 상태**(Default · Hover · Active/Pressed · Focus Ring · Loading · Disabled)를 상태 매트릭스로 나란히 비교하고, 대형 라이브 프리뷰에서 직접 hover·press·click 해 보며, **CSS · Tailwind · React TSX**로 내보내는 버튼 & 마이크로 인터랙션 스튜디오입니다.
외부 라이브러리·CDN·네트워크 요청이 전혀 없고, `index.html` 하나를 더블클릭해 `file://`로 열어도 그대로 동작합니다(Inter · JetBrains Mono 서브셋 인라인 내장).

## 핵심 기능

- **시나리오 / 세트 6종** (`1`–`6` 키)
  1. **Primary CTA** — `Get started`(spark → arrow) + ghost `Watch demo` · 신뢰 칩(12,000+ teams·SOC 2·99.99% uptime)
  2. **Checkout Pay** — `Pay ₩24,000`(trailing lock) + `Apply coupon` · 주문 요약(Starter bundle ₩24,000 / Shipping Free / Total ₩24,000)
  3. **Icon & Split Button** — 분할 `Deploy ▾`(환경 드롭다운: Preview · Staging · Production) + `☆ Star 1.4k` · `main → Production · 4 commits ahead`
  4. **Loading & Success** — `Save changes` → `Saving…` → `Saved ✓` · 알림 설정 미리보기(토글 3행)
  5. **Destructive Confirm** — danger `Delete project` + `Cancel` · 경고 배너(128 files · 42 deployments · 6 env vars)
  6. **Social / Auth** — `Continue with Google`(컬러 G 로고) + `Continue with Apple` · "or continue with email" 구분선
- **인터랙티브 상태 매트릭스 + 라이브 스테이지**
  - **라이브 프리뷰**(1.15× 스포트라이트) — 실제 `<button>`이라 hover하면 그림자·들뜸·링·셰인이 살아나고, 누르는 순간 press 변형이 재생되며, 하단 피드 바에 `Hover · Pay ₩24,000` / `Press · …`이 기록됩니다.
  - **클릭 시퀀스** — `Click → Loading → Success` 토글이 켜져 있으면 클릭 시 1.1초 `Loading`(스피너 + 시나리오 문구, `aria-busy`) → 1.5초 `Success`(성공색 + ✓) → 복귀. 시나리오마다 문구가 다릅니다(`Processing payment…` → `Paid ✓`, `Deploying…` → `Deployed ✓`, `Saving…` → `Saved ✓`, `Deleting…` → `Deleted ✓`, `Connecting…` → `Signed in ✓`, `Starting…` → `You're in ✓`). `Replay loading` 버튼·`R` 키로 언제든 다시 재생.
  - **분할 버튼 드롭다운** — `Deploy ▾`의 쉐브론 세그먼트를 누르면 환경 메뉴가 열리고, 고르면 히어로의 `main → Staging` 표시와 피드(`Environment → Staging`)가 바뀝니다.
  - **상태 매트릭스 6칸** — 같은 버튼의 `Default · Hover · Active/Pressed · Focus Ring · Loading · Disabled`를 정지 스냅샷(`data-demo` 셀렉터)으로 나란히 비교. 각 칸 아래에 실제 적용되는 변형(`translateY(-2px) · accent glow`, `scale(.97) translateY(1px)`, `:focus-visible · 2px ring`, `aria-busy · .bm-spinner`, `opacity .42 · not-allowed`)을 모노로 표시합니다.
- **룩 6종** — Stripe Clean · Linear Midnight(다크 캔버스) · Vercel Crisp(모노크롬) · Soft Tint(강조색을 섞은 파스텔 틴트 버튼·캔버스) · **Neo-Brutal**(2px 보더 + 하드 섀도, 누르면 하드 섀도가 줄며 이동) · Editorial Paper(세리프·종이 캔버스). 왼쪽 카드마다 룩 토큰으로 그린 미니 버튼 프리뷰가 있습니다.
- **마이크로 인터랙션 4종 + reduced-motion 시뮬레이션**
  - **Tactile Press** — hover 들뜸 + press `scale(.97) translateY(1px)`·그림자 수축
  - **Sheen Sweep** — hover 시 대각선 빛 반사가 0.72초 지나가는 `::before` 스윕(매트릭스 Hover 칸은 스윕 중간 위치를 고정 표시)
  - **Lift Glow** — hover `translateY(-2px)` + 강조색 글로우 그림자
  - **Crisp Border** — hover 2px 강조색 링 + 밑줄이 `scaleX(0→1)`로 그려지는 `::after`
  - **Simulate reduced motion** 토글 — `@media (prefers-reduced-motion: reduce)`와 같은 규칙을 스테이지 한정(`#bmStage[data-reduced="1"]`)으로 켜서 전환·셰인·이동을 끕니다. 내보내는 CSS에는 실제 미디어쿼리로 들어갑니다.
- **컨트롤**
  - **Size** SM(34px) / MD(44px) / LG(54px) — 높이·패딩·글자·아이콘·분할 세그먼트 크기가 함께 조정됩니다
  - **Radius 슬라이더 0–999** — 999 = Pill(완전 라운드), 빠른 칩 `Sharp · 8 · 12 · 18 · Pill`
  - **강조색 스와치 9종 + HEX 입력 + 컬러 피커** — 상대휘도로 잉크(글자색)를 `#111111`/`#ffffff`로 자동 대비, 룩을 바꾸면 그 룩의 기본 강조색으로 초기화됩니다
  - **Leading / Trailing 아이콘** — 없음 포함 16종(선 아이콘 12종 + 컬러 Google G · Apple 로고). 8열 그리드에서 클릭 선택
  - **라벨 · 보조 문구 편집** — 라벨(28자)과 버튼 아래 Supporting note(90자)가 라이브·매트릭스·내보내기에 즉시 반영, `↺ Restore scenario copy`로 시나리오 기본 문구 복원
  - **Playback 토글 2종** — `Click → Loading → Success` · `Simulate reduced motion`
- **단일 출처 내보내기 3탭** — 스테이지 라이브 CSS(`#bmStage` 스코프)와 CSS·React 내보내기가 모두 `buildButtonCSS(S, live)` 하나에서 나오고, 5개 변형(primary·ghost·danger·google·apple)의 상태별 토큰을 함께 생성합니다.
  - **CSS** — `:root` 토큰(`--bm-radius`, `--bm-bw`, `--bm-h/px/fs/gap/ic`, `--bm-font/weight/tracking`, `--bm-tr-h/a`, 변형별 `--bm-p/g/d/go/ap-bg·fg·bd·bg-h·bg-a·sh·sh-h·sh-a·sh-f·sheen`, `--bm-success`, `--bm-seg-div`) · `.bm-btn` · `.bm-btn--ghost/danger/google/apple` · `:hover/:active/:focus-visible/:disabled` · `[data-demo="hover|active|focus|loading|disabled"]` · `.is-loading/.is-success` · `.bm-spinner` + `@keyframes bm-spin` · sheen/`@keyframes bm-sheen`(Sheen Sweep일 때) · underline `::after`(Crisp Border일 때) · `.bm-split`/`.bm-btn--seg` · `@media (prefers-reduced-motion: reduce)`
  - **Tailwind** — `tailwind.config.js` `theme.extend`(색 `p/g/d/go/ap` · `borderRadius.bm` · `boxShadow`(변형별 기본/hover/active/focus) · `keyframes`/`animation` `bm-spin`·`bm-sheen`) + 유틸리티로 작성한 `Button.tsx`(기하 arbitrary 값 + 모션 `before:`/`after:`/translate 클래스)
  - **React TSX** — `BUTTON_CSS`(CSS 탭과 바이트 단위 동일) · `Button` 컴포넌트(`variant`·`loading`·`success`·`leading`·`trailing`) · `BUTTON_CONFIG` · `SequenceDemo`(클릭 → 1100ms Loading → 1500ms Success)
  - 원클릭 복사(`C`) + `button.css` / `button.tailwind.tsx` / `Button.tsx` 다운로드
- **내 프리셋** — 이름을 붙여 최대 12개 저장·적용·삭제(`localStorage`). 모든 컨트롤·문구·토글과 테마는 새로고침 후 복원되며 손상된 저장값은 범위로 클램프됩니다.
- **스튜디오 UI** — 라이트/다크 테마(`data-theme`를 `<html>`에도 적용), 1600×1028 3열(300 / 가변 / 344)에서 좌우 레일 내부 스크롤 없음 + 스테이지 스크롤 없음, ≤1180px 세로 흐름(스테이지 상단 86vh + 레일 2열), ≤760px 1열, ≤560px 스테이지는 내부 스크롤 대신 페이지 흐름으로 전환. 가로 오버플로 0.

## 단축키

| 키 | 동작 |
| --- | --- |
| `1`–`6` | 시나리오 적용 |
| `R` | 로딩 시퀀스 재생(Loading → Success) |
| `T` | 라이트 / 다크 테마 |
| `C` | 현재 코드 탭 복사 |

> 입력 필드(라벨·보조 문구·HEX·프리셋 이름·슬라이더)에 포커스가 있을 때는 `1–6`·`R`·`T`·`C` 단축키가 입력을 방해하지 않습니다.

## 실행

```bash
cd dailyapp/apps/2026-12-24-button-micro-studio
open index.html          # 또는 python3 -m http.server 8000
```

빌드 과정이 없습니다. 인터넷에 연결되지 않은 상태에서도 동작합니다.

## 대표 스크린샷

`preview.png` (3200×2056 · DPR 2) — **Checkout Pay · Stripe Clean · Lift Glow · MD · r10** 상태.

## 검증

Playwright Chromium으로 1600×1028 · 1024×900 · 390×844 및 31개 폭 스윕(1600→360)을 확인했습니다.

- 가로 오버플로 0, 콘솔·페이지 에러 0, **외부 요청 0**(`file://` 동작), 내장 폰트(Inter·JetBrains Mono) 활성, 1600×1028에서 좌우 레일 내부 스크롤 0(974=974) · 스테이지 스크롤 0(868=868), 1024×900 스테이지 667=667
- **173개 자동 체크 전부 통과** — 기본 상태·기본 렌더(시나리오 6·룩 6·모션 4·매트릭스 6칸), 라이브 hover/press 피드와 매트릭스 스냅샷 변형 일치, 클릭 시퀀스(Loading 스피너·`aria-busy` → Success 성공색·문구 → Idle), 보조 버튼 클릭, Replay 버튼, 시나리오 6종(문구·변형 클래스·히어로/부가 블록·시나리오별 Loading/Success 문구·`2` 키), 분할 버튼 환경 메뉴(열기→Staging 선택→히어로·피드 갱신), 룩 6종(강조색 초기화·Neo-Brutal 2px 보더+하드 섀도 토큰·Linear 다크 캔버스·Editorial 세리프·Soft Tint 반투명 버튼), 모션 4종(변형 토큰·셰인/밑줄 규칙 유무·Hover 스냅샷 변형·셰인 정지 밴드·라이브 셰인 애니메이션·Lift 글로우·Crisp 2px 링과 밑줄), 사이즈 3종 높이(34/44/54), radius 슬라이더 999 Pill·0 Sharp·퀵칩, 강조색 스와치·HEX(휘도 기반 잉크 #111111)·잘못된 HEX 무시·컬러피커, Leading/Trailing 아이콘 선택·`iconMeta`, 라벨·보조 문구 편집(라이브·매트릭스·CSS 반영·글자 수)·시나리오 문구 복원·입력 중 단축키 차단, reduced-motion 시뮬레이션(전환 0s·셰인 숨김·해제 복원)·시퀀스 토글, CSS/Tailwind/React 탭(`BUTTON_CSS === CSS 탭` 바이트 일치·`{`/`(` 균형·`var(--bm-*)` 정의 검사·백틱/`${` 없음), 클립보드 복사 실값·3종 다운로드 파일명/내용 일치, 프리셋 저장/적용/새로고침 복원/삭제·손상 JSON 클램프, 테마 토글·영속, `T`/`C`/`R`/`6` 단축키, 1024·390 반응형(390 매트릭스 1열·페이지 세로 스크롤)
