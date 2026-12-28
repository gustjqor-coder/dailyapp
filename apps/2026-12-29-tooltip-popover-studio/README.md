# Tooltip & Popover Studio — Day 27 (2026-12-29)

툴팁 · 팝오버 · 호버카드 오버레이 UI를 **배치 4종(상·하·좌·우) × 정렬 3종(Start·Center·End) × 오프셋·화살표**,
**트리거 3종(Hover·Click·Focus)과 열림/닫힘 딜레이**, **룩 6종 · 시나리오 6종 · 모션 3종**으로 직접 띄워 보며
**CSS / Tailwind / React TSX** 로 내보내는 단일 파일 스튜디오입니다.

- 실행 파일: `index.html` (외부 빌드·네트워크 요청 0, 더블클릭으로 바로 열림)
- 대표 스크린샷: `preview.png` (3200×2056, DPR 2 — Feature Tour Callout · Bottom · Center · Stripe Clean · Spring Pop · MD · r12 · offset 10, 열림 상태)
- 워크스페이스 사본: `/workspace/downloads/daily-app-2026-12-29.png`

## 핵심 기능

### 1. 시나리오 6종 (앵커가 놓이는 가짜 페이지까지 시나리오별로 바뀜)
| 시나리오 | 버블 내용 | ARIA 역할 | 배경 페이지 · 앵커 |
| --- | --- | --- | --- |
| **Toolbar Icon Tooltip** | `Save changes` + `⌘` `S` 키캡 | `role="tooltip"` · `aria-describedby` | Draftly 문서 편집기 — 툴바 가운데 저장 아이콘 버튼 |
| **Inline Info Popover** | ⓘ 제목 + 2단계 인증 도움말 + `Read the 2FA guide →` 링크 + 메타 | `role="dialog"` · `aria-expanded` | Acme Cloud 보안 설정 — 2FA 행의 ⓘ 버튼 |
| **User Profile Hovercard** | 아바타 · 이름/핸들 · 역할 · 소개 · 팔로워/팔로잉/게시물 3지표 · Follow 버튼 | `role="dialog"` · `aria-expanded` | Threadline 커뮤니티 피드 — `@mina.park` 멘션 칩 |
| **Rich Action Popover** | 헤더 + Pin conversation 토글 스위치 + Copy link(링크 값) 버튼 | `role="dialog"` · `aria-expanded` | Relay Mail 받은편지함 — 메시지 하단 `⋯` 버튼 |
| **Feature Tour Callout** | `Step 1 of 4` 배지 + 진행 점 4개 + 제목/문장 + Back / Next step 버튼(4단계) | `role="dialog"` · `aria-expanded` | Pulse Analytics 대시보드 — Export 버튼 |
| **Korean Local** | `고향사랑기부제` 배지 + `10만 원까지 전액 세액공제` + 안내 문장 + 답례품 한도 메타 | `role="tooltip"` · `aria-describedby` | 고향사랑e음 — `10만 원 전액 공제, 어떻게 되나요?` 도움말 버튼 |

### 2. 배치 · 정렬 · 오프셋 · 화살표
- **Top · Bottom · Left · Right** — `data-side` 로 CSS 가 갈리고, 닫힘 시 각 면 쪽에서 `--tp-shift` 만큼 미끄러져 들어옵니다.
- **Start · Center · End** — `data-align` 으로 앵커 기준 정렬(가로 배치에서는 좌/중앙/우, 좌우 배치에서는 상/중앙/하).
- **Offset 0–24px** 슬라이더 → `--tp-offset` (실측 스트립의 `gap` 이 그대로 따라옴) · **Show arrow** 토글(`data-arrow="0"` 이면 화살표 숨김)
- 맞춤 보정: 스테이지에서 선택한 면/정렬에 공간이 부족하면 `--tp-avail` 로 버블 최대 폭을 줄이고, 세로로 넘치면 페이지 콘텐츠를 `--tpg-shift` 만큼 밀어 버블이 스테이지 안에 항상 머뭅니다(내보내는 CSS의 `max-width: min(var(--tp-maxw), var(--tp-avail, 99rem))` 는 기본값이라 export 에서는 아무 영향 없음).

### 3. 룩 6종 (룩마다 대표 강조색·모서리 반경·서피스·그림자·캔버스가 함께 잡힘)
`Stripe Clean`(#635bff · r12) · `Linear Midnight`(#5e6ad2 · r10 · 다크 서피스/캔버스) · `Vercel Crisp`(#111111 · r8) ·
`Soft Glass`(#6366f1 · r16 · 반투명 서피스 + `backdrop-filter: blur(18px) saturate(1.5)` + 메시 캔버스) ·
`Neo-Brutal`(#ff5941 · r4 · 2px 보더 + `4px 4px 0 #111` 하드 섀도 + 800 제목) · `Editorial Paper`(#a63d24 · r6 · 세리프 제목)

### 4. 트리거 3종 · 딜레이 · 모션 3종 + `prefers-reduced-motion` 시뮬레이션
- **Hover** — 열림 딜레이(0–600ms) 뒤 열리고, 벗어나면 닫힘 딜레이(0–600ms) 뒤 닫힘. 트리거에 키보드 포커스가 가도 열림(접근성)
- **Click** — 클릭할 때마다 토글 + `aria-expanded` 갱신, 페이지 바깥(스테이지 안) 클릭으로 닫힘
- **Focus** — 포커스가 가면 열리고 빠지면 닫힘. **Escape** 는 어느 모드에서든 닫고 포커스를 트리거로 돌려줌
- **모션 3종** — `Spring Pop` 320ms `cubic-bezier(.34,1.56,.64,1)`(오버슈트 스케일 .86→1) · `Smooth Fade` 200ms `cubic-bezier(.22,.61,.36,1)` · `Instant Snap` 0ms `linear`
- 스테이지의 `data-reduced="1"` 로 전환을 즉시 끄고, 내보내는 CSS에는 실제 `@media (prefers-reduced-motion: reduce)` 규칙이 포함됩니다.
- **Motion Curve 카드**: 현재 모션의 베지어 곡선을 SVG로 그리고 리플레이 때 점이 같은 duration/easing으로 굴러갑니다.

### 5. 실제 인터랙션 · A11y
- 버블 안 **Follow**(Follow ↔ Following) · **Pin conversation**(스위치가 강조색으로 채워짐) · **Copy link**(클립보드에 `linear.app/c/482`) · **Read the 2FA guide**(열림 닫고 피드) · **Next step / Back / Finish**(4단계 투어, Finish 시 닫힘) 모두 동작
- **↻ Replay(R)** 는 닫힘→열림 모션 재생(도중 조작 시 취소) · **Open/Close 버튼**으로 토글
- **실시간 A11y & 실측 스트립 (6칸)**: `Role` · `ARIA link(aria-describedby / aria-expanded)` · `State(Open/Closed)` · `Side · Align · offset` · `Motion(duration)` · `Measured(버블 W×H · gap px — `offsetTop/offsetHeight` 실측)`
- 툴팁형 시나리오는 `role="tooltip"` + `aria-describedby="tpPop"`, 팝오버형은 `role="dialog"` + `aria-expanded`/`aria-controls`/`aria-haspopup="dialog"` 를 자동으로 오가고, 트리거에는 `aria-label` 이 붙습니다

### 6. 컨트롤 · 내보내기 · 프리셋
- 사이즈 `SM 230 / MD 300 / LG 370`(버블 최대 폭·글자 크기·패딩·화살표 크기), corner radius `0–24` 슬라이더 + 빠른 칩(Sharp/4/8/12/18/24), 강조색 스와치 9종 + HEX 입력 + 컬러 피커(휘도 기반 `ink` 자동 대비)
- 라이트/다크 스튜디오 테마(`data-theme` 를 `<html>` 에도 적용, `localStorage` 유지)
- **CSS** — `buildTooltipCSS(S, false)` 그대로(`:root` 토큰 + `.tp-wrap/.tp-bubble/.tp-arrow` + 배치 4종·정렬 3종 + 콘텐츠 블록 + 룩별 강조 규칙 + reduced-motion)
- **Tailwind** — `tailwind.config.js` extend 블록 + 유틸리티 클래스 `Tooltip` · `DemoTooltip`(`group` + `group-data-[open=true]:` 변형, `motion-reduce:transition-none`)
- **React TSX** — `TOOLTIP_CSS`(CSS 탭과 **바이트 단위 동일**) + `Tooltip`(Hover/Click/Focus 트리거·딜레이 타이머·Escape·바깥 클릭·`aria-describedby`/`aria-expanded`) + 현재 시나리오 버블 JSX가 들어간 `DemoTooltip`
- 복사 버튼(클립보드) · 파일 다운로드(`tooltip.css` / `tooltip.tailwind.tsx` / `Tooltip.tsx`)
- **My Presets**: 이름을 붙여 저장 · 불러오기 · 삭제(`localStorage`), 새로고침 후 상태(배치·정렬·트리거·열림 여부 포함)·테마·프리셋 복원
- 단축키: `1–6` 시나리오 · `R` 리플레이 · `T` 테마 · `C` 코드 복사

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
index.html   # 단일 파일: 앱 셸 CSS + 페이지/스테이지 크롬 CSS + 데이터 + 토큰 + buildTooltipCSS() + export + 앱 로직
README.md    # 이 문서
CLAUDE.md    # Claude Code용 구조·확장 메모
preview.png  # 3200×2056 대표 스크린샷 (DPR 2)
```

## 검증 결과 (Playwright Chromium, `file://` 로드)
- **119 / 119 자동 체크 통과** (`verify.py`, 2026-12-29)
  - **A. 로드·레이아웃 (21)** — 콘솔·페이지 에러 0, 외부 요청 0, Inter·JetBrains Mono 로드, 1600×1028 좌·우 레일 내부 스크롤 0, 가로 오버플로 0, 스테이지 928×816, 기본 상태(toolbar · top · center · offset 10 · r12 · #635bff · Stripe Clean · Spring Pop · MD · open), 버블 opacity 1/visibility visible/z 40, 화살표 회전 표시, 실측 스트립 == `measure()`(gap 10), role/aria-describedby, aria-label
  - **B. 단일 출처 CSS (11)** — 라이브 CSS(`#tpStage` 스코프) === `buildTooltipCSS(S,true)`, 스코프 제거 === CSS 탭(바이트 일치), 토큰 블록/@media 밖 모든 규칙이 `#tpStage` 스코프, reduced-motion 오버라이드 블록, 토큰·괄호 균형, React `TOOLTIP_CSS` === CSS 탭(바이트 일치), React/Tailwind export 필수 요소, 룩/모션 변경 시 라이브 CSS·코드 박스 갱신
  - **C. 시나리오 6종 (8)** — 역할(`tooltip`/`dialog`)·`aria-describedby`/`aria-expanded`·`aria-controls`·`aria-haspopup`·`aria-label`·제목·선택자·스테이지 배지, hovercard 페이지(작성기+멘션+포스트 2), Korean 페이지(고향사랑e음)
  - **D. 배치·정렬·오프셋·화살표 (15)** — 4면 실측 지오메트리(버블이 해당 면에 gap 10px), Start/Center/End 가로·세로 정렬 실측(±1.5px), offset 0/24 → gap 0/24, 화살표 토글 display none/block
  - **E. 룩·강조색·사이즈·반경 (19)** — 6종 룩의 accent·radius·data-look·border-radius·backdrop-filter·Neo-Brutal 2px 보더+하드 섀도, 스와치/HEX/컬러 피커, 휘도 기반 ink(흰 강조색 → #111111, #0ea5e9 → #111111), radius 0/18, SM/MD/LG 최대 폭 230/300/370 실측
  - **F. 모션·reduced (6)** — 3종 transition duration/easing 실측(comma 목록 첫 값)·curve path·ease 라벨, reduced ON → 0s + `data-reduced=1`, OFF → 0.32s 복원
  - **G. 트리거·타이밍·키보드·버블 액션 (19)** — Hover 열림/닫힘 딜레이 경계(70ms 닫힘 유지·220ms 열림 / 60ms 열림 유지·220ms 닫힘), Click 토글+aria-expanded+바깥 클릭, Focus 열림/블러 닫힘, Escape 닫힘+포커스 복귀, Open/Close 버튼 라벨, R 리플레이(닫힘→열림), `1–6`/`T` 단축키·테마 유지, Follow/Pin/Copy link/Next·Back·Finish/가이드 링크, Hover 모드 키보드 포커스 열림·블러 닫힘
  - **H. 내보내기 UI (7)** — 탭 전환, 복사(클립보드 = 코드), `tooltip.css`/`tooltip.tailwind.tsx`/`Tooltip.tsx` 다운로드 일치, `C` 단축키, 사이드 변경 시 코드 박스 갱신
  - **I. 프리셋·저장 (6)** — 빈 이름 거부, 저장/목록/localStorage, 새로고침 복원(상태·프리셋), 적용·삭제, 삭제 후 새로고침 유지
  - **J. 반응형 (5)** — 1600×1028, 1024×900(스테이지 위 + 레일 2열), 390×844(1열 흐름·가장 넓은 요소 ≤ 391px), **18개 폭 × 4 시나리오 × 2면 = 144회** 스윕 가로 오버플로 0, **3 뷰포트 × 6 시나리오 × 4면 × 3정렬 = 216 조합** 버블이 스테이지 밖으로 잘리지 않음
  - **K. 조합·단일 출처 (3)** — 6 시나리오 × 4면 × 3정렬 × 6룩 × 3모션 = **1,296 조합** 무에러 적용, 무작위 24조합 스테이지 내부·gap==offset, 무작위 상태에서 live == export == React `TOOLTIP_CSS`
  - **L. 최종 (4)** — 전 과정 콘솔·페이지 에러 0, 외부 요청 0, blob 요청 ≤ 3(다운로드), 1600 레이아웃 복원·기본 상태
- 다운로드 산출물(기본 상태 기준): `tooltip.css` 16.1KB · `tooltip.tailwind.tsx` 5.4KB · `Tooltip.tsx` 22.4KB
- 단일 파일 크기: `index.html` 약 271KB (Inter · JetBrains Mono 서브셋 base64 포함)

## 디자인 메모
- 라이트 기준 `#e9ecf2` 캔버스 + 점 그리드 스테이지, 3열 300 / 가변 / 344 레이아웃(1600×1028), ≤1180px 세로 흐름, ≤760px 1열
- 스테이지의 가짜 페이지 6종(편집기 · 보안 설정 · 커뮤니티 피드 · 받은편지함 · 분석 대시보드 · 고향사랑e음)은 모두 `--tp-*` 토큰으로만 색을 칠해 룩 전환이 페이지까지 따라옵니다
- 버블은 회전 45° 사각형 화살표 + 면/정렬별 `transform-origin` 으로 자라나고, 열림 상태는 `data-open="true"` 하나로만 제어됩니다
