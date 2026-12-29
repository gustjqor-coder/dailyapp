# Stepper & Wizard Studio — Day 28 (2026-12-30)

멀티스텝 위저드 · 프로그레스 스텝퍼 · 온보딩/결제 진행 표시 UI를
**레이아웃 4종(Horizontal Top · Horizontal Compact · Vertical Left · Segmented Bar)**,
**시나리오 6종 · 룩 6종 · 모션 3종 · 마커 3종(Check · Number · Dot)** 으로 조율하고
**CSS / Tailwind / React TSX** 로 내보내는 단일 파일 스튜디오입니다.

- 실행 파일: `index.html` (외부 빌드·네트워크 요청 0, 더블클릭으로 바로 열림)
- 대표 스크린샷: `preview.png` (3200×2056, DPR 2 — Checkout Flow · Horizontal Top · Stripe Clean · Smooth Fill · MD · r999 · Step 2/4 Shipping)
- 워크스페이스 사본: `/workspace/downloads/daily-app-2026-12-30.png`

## 핵심 기능

### 1. 시나리오 6종 (배경 페이지 · 문구 · 단계 카드까지 시나리오별로 바뀜)
| 시나리오 | 단계 | 기본 레이아웃 | 배경 앱 |
| --- | --- | --- | --- |
| **Checkout Flow** | Cart → Shipping → Payment → Confirm (4) | Horizontal Top | Northwind Supply |
| **Account Onboarding** | Profile → Preferences → Team → Ready (4) | Horizontal Compact | Acme Cloud |
| **SaaS Workspace Setup** | Plan → Domain → Launch (3) | Segmented Bar | Launchpad |
| **Document Approval** | Draft → Legal → Finance → Approved (4) | Vertical Left | Paperline |
| **Travel Booking** | Dates → Flight → Hotel → Extras → Pay (5) | Horizontal Top | Skyline |
| **Korean Local** | 고향사랑기부제 — 지자체 선택 → 답례품 → 본인인증 → 기부 완료 (4) | Segmented Bar | 고향사랑e음 |

시나리오를 고르면 그 시나리오에 어울리는 기본 레이아웃이 함께 잡히고, 이후 레이아웃 타일로 자유롭게 바꿀 수 있습니다.
단계마다 제목·설명·상세 행 3개(`sw-rows`)와 시나리오별 Error/Warning 문구가 들어 있습니다.

### 2. 레이아웃 4종
- **Horizontal Top** — 마커 위 가로 연결선 + 단계 라벨/설명. 각 단계가 같은 폭(`flex:1`)으로 놓이고, 완료된 단계 뒤 연결선이 `scaleX(0→1)`로 채워집니다.
- **Horizontal Compact** — 번호/점 마커와 연결선만 한 줄로(최대 440px 중앙 정렬), 라벨은 카드 상단의 `Step 2 of 4 · Shipping` 인디케이터로 이동.
- **Vertical Left** — 좌측 세로 타임라인(마커 + 세로 연결선)과 우측 단계 카드의 2열 그리드. 640px 이하에서는 세로 1열로 쌓입니다.
- **Segmented Bar** — 상단 6px 세그먼트 바(완료=가득 참, 현재=55% 부분 채움, 경고/오류=색상 전환) + `Step N of M · 라벨` 인디케이터 + 카드.

### 3. 룩 6종 (룩마다 대표 강조색·모서리 반경·서피스·그림자·캔버스가 함께 잡힘)
`Stripe Clean`(#635bff · r999 · 알약 버튼/원형 마커) · `Linear Midnight`(#5e6ad2 · r10 · 다크 서피스/캔버스 + 완료 마커 글로우) ·
`Vercel Crisp`(#111111 · r8) · `Soft Pill`(#6366f1 · r999 · 반투명 서피스 + `backdrop-filter: blur(18px) saturate(1.5)` + 메시 캔버스) ·
`Neo-Brutal`(#ff5941 · r4 · 2px 보더 + `4px 4px 0 #111` 하드 섀도 + 800 제목) · `Editorial Paper`(#a63d24 · r6 · 세리프 제목)

### 4. 모션 3종 + `prefers-reduced-motion` 시뮬레이션
- **Smooth Fill** 280ms `cubic-bezier(.22,.61,.36,1)` · **Spring Pop** 380ms `cubic-bezier(.34,1.36,.64,1)`(현재 마커 `scale(1.12)` 팝) · **Instant Snap** 0ms `linear`
- 연결선 채움(`transform: scaleX/scaleY`), 마커 팝, 세그먼트 바, 카드 본문 등장(`@keyframes swIn`)이 모두 같은 `--sw-dur` / `--sw-ease` 토큰을 씁니다.
- 스테이지의 `data-reduced="1"` 로 전환·애니메이션을 즉시 끄고, 내보내는 CSS에는 실제 `@media (prefers-reduced-motion: reduce)` 규칙이 포함됩니다.
- **Motion Curve 카드**: 현재 모션의 베지어 곡선을 SVG로 그리고 리플레이 때 점이 같은 duration/easing으로 굴러갑니다.

### 5. 단계 이동 · 상태 · 접근성
- **Prev / Next / 클릭 점프 / Reset**: 카드 하단 `← Back` · `Reset` · `Continue →`(마지막 단계에서는 `Finish ✓`, 누르면 처음으로), 상단 툴바 `↺ Reset`, 단계 버튼 클릭 점프, `←/→`(및 `Home/End`) 키보드 이동
- **현재 단계 Error / Warning 시뮬레이션**: 현재 마커가 오류색/경고색 + `!` 글리프로 바뀌고, 라벨·배지(Error/Warning)·`role="alert"` 알림 박스가 시나리오 문구와 함께 표시됩니다. 다른 단계로 이동하면 상태가 초기화됩니다
- **잠금 단계**: `Lock future steps` 토글을 켜면 현재 이후 단계가 `data-locked="1"` · `aria-disabled="true"` · `tabindex="-1"` 이 되고 클릭 점프·`Home/End`·`→`가 막힙니다(`Continue`로 한 단계씩만 진행)
- **ARIA**: `<ol class="sw-steps" role="list" aria-label="… progress">`, 현재 단계 버튼 `aria-current="step"`, 잠금 단계 `aria-disabled="true"`, 각 버튼 `aria-label="Step 2 of 4: Shipping — current"`, 스텝퍼 안에서 `←/→`를 누르면 단계와 포커스가 함께 이동
- **실시간 Design Spec 스트립 (6칸)**: `Steps(총 단계·완료 수)` · `Position(현재 위치·라벨)` · `Layout` · `Motion(duration)` · `Easing(cubic-bezier)` · `A11y(aria-current="step")`

### 6. 컨트롤 · 내보내기 · 프리셋
- **Shape & Accent** — Size `SM 24 / MD 30 / LG 36`(마커·글자·패딩·버튼 높이), Corner radius `0–999` 슬라이더 + 퀵칩(Sharp · 4 · 8 · 12 · 24 · Pill), 강조색 스와치 9종 + HEX 입력 + 컬러 피커(휘도 기반 `ink` 자동 대비)
- **Marker** — Check(완료 시 체크마크) · Number(1·2·3) · Dot(점) 3종, **Current Step State** — None · Warning · Error
- **단일 출처 `buildStepperCSS(S, live)`** — 하나의 함수가 ① 스테이지 라이브 CSS(`#swStage` 스코프) ② CSS 탭(`:root` 토큰 + `.sw-*` 규칙 ③ React `STEPPER_CSS` 템플릿 리터럴을 만들고, CSS 탭과 `STEPPER_CSS` 는 **바이트 단위로 동일**합니다.
- **내보내기 3탭** — CSS · Tailwind(`tailwind.config.js` extend + 유틸리티 클래스 `Stepper.tsx`) · React TSX(`STEPPER_CSS` + `Stepper`(키보드·잠금·상태·카드) + `DemoStepper`), 복사 버튼과 파일 다운로드(`stepper.css` / `stepper.tailwind.tsx` / `Stepper.tsx`)
- **My Presets** — 이름을 붙여 최대 12개 저장 · 불러오기 · 삭제(`localStorage`), 새로고침 후 상태(시나리오·레이아웃·단계·상태·마커·룩·모션·사이즈·반경·강조색·잠금)·테마·프리셋 복원
- **라이트/다크 스튜디오 테마**(`data-theme` 를 `<html>` 에도 적용, `localStorage` 유지)

### 단축키
| 키 | 동작 |
| --- | --- |
| `1`–`6` | 시나리오 전환 (기본 레이아웃 포함) |
| `←` / `→` | 이전 / 다음 단계 (`Home` / `End` 첫·마지막 단계) |
| `R` | 진행 리플레이 (1단계부터 현재 단계까지 채움 재생) |
| `T` | 라이트/다크 테마 |
| `C` | 현재 코드 탭 복사 |

## 실행 방법
```bash
# 그냥 열기
open index.html            # macOS
xdg-open index.html        # Linux
# 또는 로컬 서버
python3 -m http.server 8080   # → http://localhost:8080/
```
빌드 도구·설치 과정 없이 단일 `index.html`(Inter · JetBrains Mono 서브셋 woff2 base64 내장)만 있으면 동작합니다.

## 구조
```
index.html   # 단일 파일: 앱 셸 CSS + 스테이지 크롬 CSS + 데이터 + 토큰 + buildStepperCSS() + export + 앱 로직
README.md    # 이 문서
CLAUDE.md    # Claude Code용 구조·확장 메모
preview.png  # 3200×2056 대표 스크린샷 (DPR 2)
```

## 검증 결과 (Playwright Chromium, `file://` 로드, 2026-12-30)
- **191 / 191 자동 체크 통과** (`verify.py`)
  - **A. 로드·레이아웃 (21)** — 콘솔·페이지 에러 0, 외부 요청 0, Inter·JetBrains Mono 로드, 1600×1028 문서 가로 오버플로 0, 좌·우 레일 내부 스크롤 0(974=974), 스테이지 페이지 스크롤 0, 기본 상태(checkout · top · step 2/4 · check · #635bff · r999 · Smooth Fill · MD), `role="list"` · `aria-current="step"` · aria-label, 현재 마커 강조색, 스펙 스트립 6칸, 카드·곡선 카드
  - **B. 단일 출처 CSS (9)** — 주입된 라이브 CSS === `buildStepperCSS(S,true)`, 스코프 제거 === CSS 탭(바이트 일치), `STEPPER_CSS` === CSS 탭(바이트 일치), reduced 오버라이드가 마지막 한 줄뿐, CSS에 백틱·`</script>` 없음, Tailwind/React export 필수 요소
  - **C. 시나리오 6종 (26)** — 각 시나리오의 단계 라벨(4·4·3·4·5·4), 기본 레이아웃(top/compact/segmented/vertical/top/segmented), 2단계에서 시작, 상단 배지 일치
  - **D. 레이아웃 4종 (23)** — 데이터·스펙 셀, Top 가로 연결선 2px·라벨 표시, Compact 라벨 숨김·인디케이터·440px, Vertical 2열 그리드·세로 2px 연결선·카드가 타임라인 오른쪽, Segmented 레일 숨김·6px 바·완료 100%/현재 55%·인디케이터
  - **E. 룩 6종 (29)** — 6종 각각 accent·radius·마커 배경·라이브 CSS 토큰 반영, Neo-Brutal 2px 보더+하드 섀도+800 제목, Linear 다크 캔버스, Editorial 세리프, Soft Pill backdrop blur
  - **F. 모션·reduced (19)** — 3종 스펙·transition duration·현재 마커 팝 배율(1.04 / 1.12 / 1), 곡선 경로 변화, reduced ON → `0s`+`animation:none`+`data-reduced=1`, OFF 복원
  - **G. 단계 이동 (10)** — Continue/Back/클릭 점프/카드 Reset/툴바 Reset/Finish(처음으로)/범위 밖 거부/aria-current 이동/스펙 갱신
  - **H. 잠금 단계 (8)** — 이후 단계 `data-locked`·`aria-disabled`·`tabindex=-1`, 클릭·`→` 차단, Continue로 한 단계 해제, Back 동작, 해제 후 모든 잠금 속성 제거·점프 복원
  - **I. 키보드·단축키 (14)** — 전역 ←/→/Home/End, 스텝퍼 안 화살표 이동+포커스 이동, `T` 테마+저장, `1–6` 시나리오, `C` 복사(클립보드===CSS), `R` 리플레이(1단계로 리셋→현재 단계까지 채움)
  - **J. 상태 (9)** — Error/Warning이 현재 단계에만(`data-status`), 마커 오류색·`!` 글리프, `role="alert"` 문구, 배지 Error/Warning, None 제거, 이동 시 초기화
  - **K. 마커 (4)** — Check/Number/Dot 표시 전환, 점 크기 9px(@MD)
  - **L. 사이즈·반경·강조색 (10)** — SM/MD/LG 마커 24/30/36px, radius 0(각진) / 999(원형 마커 15px·카드 32px 캡), 퀵칩, 스와치/HEX/컬러 피커, 휘도 기반 ink(#ff5941→#111111, #111111→#ffffff)
  - **M. 내보내기 (7)** — 탭 전환, 복사, `stepper.css` / `stepper.tailwind.tsx` / `Stepper.tsx` 다운로드(파일명·내용 일치)
  - **N. 프리셋·저장 (7)** — 저장/목록/localStorage, 단계·상태·레이아웃 포함, 적용, 새로고침 복원(상태·프리셋·알림 렌더), 삭제
  - **O. 반응형 (5)** — **18개 폭 × 4 레이아웃 = 72회** + **18개 폭 × 6 시나리오 = 108회** 가로 오버플로 0, **6 시나리오 × 4 레이아웃 × 6 룩 × 3 모션 = 432 조합** 1600×1028 스테이지 밖 잘림/내부 오버플로 0, 1024 스택 레이아웃·390 1열 오버플로 0
  - **P. 테마 (3)** — 다크 적용·저장·새로고침 유지, 버튼 토글
  - **Q. 최종 (2)** — 전 과정 콘솔·페이지 에러 0, 외부 요청 0
- 다운로드 산출물(기본 상태 기준): `stepper.css` 16.9KB · `stepper.tailwind.tsx` 8.0KB · `Stepper.tsx` 24.4KB
- 단일 파일 크기: `index.html` 약 255.6KB (Inter · JetBrains Mono 서브셋 base64 포함)

## 디자인 메모
- 라이트 기준 `#e9ecf2` 캔버스 + 점 그리드 스테이지, 3열 300 / 가변 / 344 레이아웃(1600×1028), ≤1180px 세로 흐름, ≤760px 1열
- 스테이지의 가짜 앱 페이지 6종은 모두 `--sw-*` 토큰으로만 색을 칠해 룩 전환이 페이지·카드·스텝퍼까지 함께 따라옵니다
- 마커는 크기(`--sw-marker`)만큼 반경을 그대로 쓰고(`border-radius: var(--sw-radius)`), 카드·버튼은 각각 `min(var(--sw-radius), 32px)` · `min(var(--sw-radius), var(--sw-btn-h))` 로 캡해 radius 999(Pill)에서도 카드가 과하게 둥글어지지 않습니다
- 세그먼트 바의 현재 조각은 55%만 채워 "진행 중"을 표현하고, 완료된 단계 뒤로만 연결선이 채워집니다
