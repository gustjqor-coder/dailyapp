# Accordion & FAQ Studio — Day 25 (2026-12-27)

아코디언 · FAQ · 디스클로저 UI의 **열림/닫힘 모션(`grid-template-rows` 0fr→1fr)** 과 **아이콘 회전(Plus→Cross / Chevron / Caret / Arrow)**,
**단일/다중 열림**을 6종 룩 · 6종 시나리오로 직접 만져 보고 **CSS / Tailwind / React TSX** 로 내보내는 단일 파일 스튜디오입니다.

- 실행 파일: `index.html` (외부 빌드·네트워크 요청 0, 더블클릭으로 바로 열림)
- 대표 스크린샷: `preview.png` (3200×2056, DPR 2, SaaS FAQ · Stripe Clean · Plus → Cross · Smooth Grid · Security 항목 열림)
- 워크스페이스 사본: `/workspace/downloads/daily-app-2026-12-27.png`

## 핵심 기능

### 1. 시나리오 6종
| 시나리오 | 항목 | 본문 블록 |
| --- | --- | --- |
| **SaaS FAQ** | 결제·환불·보안(SOC 2 배지)·할인·해지 5개 | 문단 · 키/값 표 · 불릿 · 팁 노트 |
| **Settings Group** | Account & profile · Notifications · Connected apps · Security & sessions 4개 | 설정 행(키/값) · 팁 노트 |
| **Product Specs** | Size & weight · Materials & finish · Shipping & delivery · Warranty & returns 4개 | 스펙 행 · 배송 타임라인 · 불릿 |
| **Order Tracking** | Order summary · Delivery timeline · Shipping address · Payment & invoice 4개 | 주문 행(₩) · 배송 타임라인(완료/현재/예정) |
| **Docs Sidebar Tree** | Getting started · Components · Theming · Deployment 4개 | 중첩 트리(하위 페이지·가이드) |
| **Korean Local** | 예약·환불·가족 일정(등하원·연장 돌봄)·준비물·필요경비 영수증 5개 | 한국어 문단 · 키/값 · 불릿 |

### 2. 룩 6종
`Stripe Clean` · `Linear Midnight` · `Vercel Crisp` · `Soft Cards` · `Neo-Brutal` · `Editorial Paper`

각 룩은 캔버스·서피스·보더 두께(1–2px)·그림자·간격(gap)·열림 테두리/그림자·호버/열림 글자색·아이콘 박스·배지·제목 글꼴(Editorial은 세리프) 토큰을 모두 포함합니다.
룩을 고르면 대표 아이콘(Stripe/Vercel → Plus, Linear/Soft → Chevron, Neo-Brutal → Caret, Editorial → Arrow)과 강조색이 함께 잡힙니다.

### 3. 아이콘 4종 · 모션 3종
- **아이콘**: `Plus → Cross`(45° 회전) · `Chevron Down`(180° 플립) · `Caret / Triangle`(180° 플립) · `Arrow Right`(90° 회전) — 열림 시 SVG만 회전하고 아이콘 박스는 그대로
- **모션**: `Smooth Grid` `320ms cubic-bezier(.22,.61,.36,1)` · `Spring Pop` `380ms cubic-bezier(.34,1.36,.64,1)`(오버슈트) · `Instant Snap` `0ms linear`
- **`prefers-reduced-motion` 시뮬레이션** 토글: 스테이지에 `data-reduced="1"` 을 걸어 패널·본문·아이콘 전환을 즉시 끕니다. 내보내는 CSS에는 실제 `@media (prefers-reduced-motion: reduce)` 규칙이 포함됩니다.
- **Motion Curve 카드**: 현재 모션의 베지어 곡선을 SVG로 그리고, 열림/리플레이 때 점이 같은 duration/easing으로 굴러갑니다.

### 4. 실제 아코디언 인터랙션 (ARIA 완비)
- 헤더 클릭으로 열기/닫기, Single-open 모드에서는 하나만 열림 · Multi-open에서는 여러 개 동시에 열림
- 키보드: `↑` `↓` 로 헤더 포커스 이동(비활성 항목 건너뛰기, 순환) · `Home` `End` · `Enter` / `Space` 로 토글
- `aria-expanded` · `aria-controls` · `role="region"` · `aria-labelledby` · `h2 > button` 구조, 닫힌 패널은 `inert` + `aria-hidden="true"`
- 패널은 `display: grid; grid-template-rows: 0fr → 1fr` 로 높이를 애니메이션하고, 본문은 `opacity` + `translateY` 로 살짝 따라옵니다
- 스테이지 도구: **Expand all** · **Collapse all** · **↻ Replay**(`R`, 닫힘 → 열림 순으로 모션 재생, 빈 상태면 첫 항목 열기)
- 스테이지 하단 **Design Spec 스트립**에 현재 열린 항목 수 · 동작 모드/리스트 스타일 · 아이콘/회전각 · duration · easing을 실시간 표시

### 5. 컨트롤
- 시나리오 6 · 룩 6 · 아이콘 4 · 모션 3
- 사이즈 `SM 40px` / `MD 48px` / `LG 56px`, corner radius 슬라이더 `0–20`(Sharp/4/8/12/20 빠른 칩)
- 강조색 스와치 9종 + HEX 입력 + 컬러 피커 (밝기에 따라 `ink` 자동 대비 — `#ff5941`은 어두운 글자, `#6366f1`은 흰 글자)
- 옵션 토글: **Single-open (accordion mode)** ↔ Multi-open, **Divided flush list** ↔ Separated cards, **Disable last item**(`disabled` + `aria-disabled`, 키보드 탐색에서 제외)
- 라이트/다크 앱 테마 (`data-theme` 를 `<html>`에도 적용, `localStorage` 유지)

### 6. 내보내기 3종 · 프리셋
- **CSS** — `buildAccordionCSS(S, false)` 그대로. `:root` 토큰 + `.af-list / .af-item / .af-head / .af-ico / .af-panel / .af-body` + 본문 블록(`.af-bullets / .af-rows / .af-steps / .af-tree / .af-note`) + flush 변형 + `@media (prefers-reduced-motion: reduce)`
- **Tailwind** — `tailwind.config.js` extend 블록 + 유틸리티 클래스 `Accordion.tsx` (`data-[open=true]:` · `group-data-[open=true]:` 변형, `grid-rows-[0fr] → grid-rows-[1fr]`, `rotate-[45deg]`)
- **React TSX** — `ACCORDION_CSS`(CSS 탭과 **바이트 단위 동일**) + `ACCORDION_ITEMS`(시나리오 6종 중 현재 항목·본문 JSX) + `Accordion` · `DemoAccordion` (키보드 내비게이션·ARIA·`inert`·`SINGLE_OPEN`/`DEFAULT_OPEN` 포함)
- 복사 버튼(클립보드) · 파일 다운로드(`accordion.css` / `accordion.tailwind.tsx` / `Accordion.tsx`)
- **My Presets**: 이름을 붙여 저장 · 불러오기 · 삭제 (`localStorage`), 새로고침 후 상태(열린 항목 포함)·테마·프리셋 복원
- 단축키: `1–6` 시나리오 · `E` 모두 펼치기/접기 · `R` 토글 리플레이 · `T` 테마 · `C` 코드 복사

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
index.html   # 단일 파일: 앱 셸 CSS + 스테이지 크롬 CSS + 데이터 + 토큰 + buildAccordionCSS() + export + 앱 로직
README.md    # 이 문서
CLAUDE.md    # Claude Code용 구조·확장 메모
preview.png  # 3200×2056 대표 스크린샷 (DPR 2)
```

## 검증 결과 (Playwright Chromium, `file://` 로드)
- **155 / 155 자동 체크 통과** (`verify.py`, 2026-12-27)
  - 로드·레이아웃: 콘솔·페이지 에러 0, 외부 요청 0, Inter·JetBrains Mono 로드, 1600×1028에서 좌·우 레일 내부 스크롤 0 · 스테이지 내부 스크롤 0 · 가로 오버플로 0
  - 단일 출처 CSS: 라이브 CSS(`#afStage` 스코프) === `buildAccordionCSS(S,true)`, 스코프를 제거하면 CSS 탭(`buildAccordionCSS(S,false)`)과 문자열 일치, React `ACCORDION_CSS` === CSS 탭(바이트 단위), 변수 참조·괄호 균형·템플릿 안전성, 핵심 셀렉터 34종
  - 인터랙션: 클릭 열기/닫기, Single-open 전환, 패널 실측 높이(열림 > 60px / 닫힘 0px), `aria-expanded`/`inert`/`aria-hidden`, `↑/↓/Home/End/Enter/Space` 키보드, `E`·`R`·`C` · `1–6` · `T` 단축키, 리플레이(닫힘→열림 복원, 사용자 클릭 시 취소)
  - 옵션 3종: Multi-open 동시 열림 · Single-open 정규화 · Flush 리스트(컨테이너 박스·구분선·gap 0) · Disable last(`disabled` + `aria-disabled`, 클릭 무시, 키보드 건너뛰기, 열려 있던 마지막 항목 닫힘)
  - 룩 6종 × 아이콘 4종 × 모션 3종 × reduced-motion 시뮬레이션: 토큰·스테이지 배경색·보더 두께·아이콘 회전각(실측 45°/180°/180°/90°)·transition duration/easing, 모션 곡선 3종이 서로 다름
  - 시나리오 6종: 항목 수(5/4/4/4/4/5) · 제목 · 질문 목록 · 열림 초기화 · 본문 블록(`af-rows`/`af-bullets`/`af-steps`/`af-tree` 중첩/`af-note`) 렌더, Expand all 후 모든 패널 높이·본문 확인
  - 사이즈 SM/MD/LG, radius 0/8/20 + 퀵칩, 스와치·HEX·컬러피커·휘도 기반 ink(#ff5941→#111111, #6366f1→#ffffff)
  - 내보내기 3탭 내용 일치, 클립보드 복사(실값 확인), 다운로드 3종 파일명·내용 일치(`accordion.css` / `accordion.tailwind.tsx` / `Accordion.tsx`)
  - 프리셋 저장/Enter 저장/적용/삭제, 새로고침 후 상태·열린 항목·flushed·다중 열림·테마·프리셋 복원
  - 반응형: 1024×900(스테이지 상단 + 레일 2열), 390×844(1열·스테이지 자동 높이·spec 2열·탭 동작·다크 모두 오버플로 0), 20개 폭 × 4개 시나리오 폭 스윕에서 가로 오버플로 0
- 대표 스크린샷: 3200×2056 PNG (DPR 2), `preview.png` / `downloads/daily-app-2026-12-27.png`
- 파일 크기: `index.html` 약 243 KB (248,366 bytes, 글꼴 base64 포함), `preview.png` 약 667 KB (683,254 bytes)

## 참고
- 앱 화면(좌우 레일)의 라이트/다크 테마와 스테이지의 룩(캔버스)은 독립입니다. Linear Midnight는 스테이지가 어두운 룩입니다.
- 내보내는 CSS의 본문 블록 클래스(`af-rows`, `af-bullets`, `af-steps`, `af-tree`, `af-note`)는 시나리오 콘텐츠용이며 그대로 React export의 JSX와 짝을 이룹니다.
- Editorial Paper의 세리프 스택은 `Iowan Old Style → Palatino → Georgia → AppleMyungjo → Nanum Myeongjo → Noto Serif CJK KR → serif` 이며, 다른 프로젝트에서는 해당 폰트를 연결하거나 시스템 폴백을 그대로 쓰면 됩니다.
- `Expand all`은 Single-open 모드에서도 모든 항목을 엽니다. 그 뒤 헤더를 누르면 그 항목만 남기고 나머지가 닫혀 Single-open 규칙으로 돌아갑니다.
