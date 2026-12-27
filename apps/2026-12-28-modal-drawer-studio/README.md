# Modal & Drawer Studio — Day 26 (2026-12-28)

모달 · 드로어 · 바텀 시트 UI를 **배치 4종(센터 다이얼로그 · 우측 드로어 · 바텀 시트 · 좌측 내비 시트)** 과 **백드롭 딤·블러**, **룩 6종 · 시나리오 6종 · 모션 3종**으로 직접 열고 닫아 보며
**CSS / Tailwind / React TSX** 로 내보내는 단일 파일 스튜디오입니다.

- 실행 파일: `index.html` (외부 빌드·네트워크 요청 0, 더블클릭으로 바로 열림)
- 대표 스크린샷: `preview.png` (3200×2056, DPR 2 — Filter Drawer · Right Drawer · Stripe Clean · Smooth Slide · MD · r14 · dim 45% / blur 2px, 열림 상태)
- 워크스페이스 사본: `/workspace/downloads/daily-app-2026-12-28.png`

## 핵심 기능

### 1. 시나리오 6종 (뒤에 깔리는 가짜 페이지까지 시나리오별로 바뀜)
| 시나리오 | 다이얼로그 내용 | 폭/버튼 | 배경 페이지 |
| --- | --- | --- | --- |
| **Confirm Delete** | 파괴적 경고 블록(영향 범위) + 삭제 항목 표 + `Cancel` / `Delete project`(danger) | MD · danger 버튼 | Acme Studio 프로젝트 그리드 |
| **Create Project** | 프로젝트 이름 인풋(URL 힌트) · Team 셀렉트(Design/Product/Engineering/Marketing) · Public visibility 스위치 | MD · primary 버튼 | Acme Studio 프로젝트 그리드 |
| **Filter Drawer** | Category 다중 체크(개수 배지) · Size 칩(S–XXL, 토글 가능) · Price range 트랙(₩60,000–₩140,000) · In stock only 스위치 | MD · `Reset` / `Show 12 results` | Studio Shop 4열 상품 그리드 |
| **Mobile Share Sheet** | 하단 시트 핸들 바 · 빠른 연락처 5명 · 링크 복사 박스 · 액션 리스트(Copy link / Send in Messages / Save to Reading list / Report post) | MD · `Cancel` / `Share` | Journal 모바일 아티클(440px 컬럼) |
| **Cookie & Privacy** | 안내 문단 + 동의 스위치 3종(Strictly necessary는 켜짐·비활성) | MD · `Reject all` / `Accept all` | The Field Notes 에세이(세리프 인용구) |
| **Korean Local** | 한국어 결제 확인 — 야탑 베이커리 주문 요약(식빵·크루아상·아메리카노) · 금액 표 · 신한카드 결제 수단 · 무료 취소 안내 | MD · `취소` / `₩22,000 결제하기` | 야탑 베이커리 주문서(2단 레이아웃) |

### 2. 배치 / 서피스 4종
- **Centered Dialog** — 가운데 정렬, 폭 360/460/620(SM/MD/LG), 닫힘 시 `translateY(16px) scale(.96)`
- **Right Drawer** — 오른쪽에 붙어 전체 높이, 폭 300/380/480, 왼쪽 모서리만 라운드, 닫힘 시 `translateX(104%)`
- **Bottom Sheet** — 아래에 붙어 가운데 정렬, 폭 420/520/640(최대 높이 88%), 위쪽 모서리만 라운드, 닫힘 시 `translateY(104%)`
- **Left Nav Sheet** — 왼쪽에 붙어 전체 높이, 오른쪽 모서리만 라운드, 닫힘 시 `translateX(-104%)`
- 바텀 시트일 때만 핸들 바(`.md-handle`)가 보입니다(시나리오의 `handle: true` + 배치 `bottom` 조건).

### 3. 룩 6종 (룩마다 대표 강조색·모서리 반경·서피스·그림자·백드롭 색이 함께 잡힘)
`Stripe Clean`(#635bff · r14) · `Linear Midnight`(#5e6ad2 · r12 · 다크 서피스) · `Vercel Crisp`(#111111 · r8) ·
`Soft Frost`(#6366f1 · r22 · 반투명 서피스 + `backdrop-filter: blur(22px) saturate(1.5)` + 메시 캔버스) ·
`Neo-Brutal`(#ff5941 · r4 · 2px 보더 + `7px 7px 0 #111` 하드 섀도) · `Editorial Paper`(#a63d24 · r6 · 세리프 제목)

### 4. 모션 3종 + `prefers-reduced-motion` 시뮬레이션
- **Spring Pop** `420ms cubic-bezier(.34,1.32,.64,1)` (오버슈트) · **Smooth Slide** `320ms cubic-bezier(.22,.61,.36,1)` · **Instant Snap** `0ms linear`
- 스테이지의 `data-reduced="1"` 로 전환을 즉시 끄고, 내보내는 CSS에는 실제 `@media (prefers-reduced-motion: reduce)` 규칙이 포함됩니다.
- **Motion Curve 카드**: 현재 모션의 베지어 곡선을 SVG로 그리고 리플레이 때 점이 같은 duration/easing으로 굴러갑니다.

### 5. 백드롭과 실제 인터랙션
- **Dim 0–80%** 슬라이더 → `--md-dim: rgba(dimRgb, 0.45)` · **Blur 0–20px** 슬라이더 → `--md-blur` + 백드롭 `backdrop-filter: blur()`
- **Close on backdrop click** 토글(켜면 백드롭 클릭으로 닫힘, 끄면 "ignored" 피드백) · **Show close × button** 토글
- **Escape** 항상 닫힘 · **O / Space / 툴바 버튼** 으로 열기·닫기 · **↻ Replay(R)** 는 닫힘→열림 모션 재생(도중 조작 시 취소)
- 푸터 버튼(Cancel/OK), × 버튼, 공유 액션 행, 필터 칩, 스위치, 링크 복사 버튼 모두 실제로 동작하고 피드 바에 결과를 남깁니다
- **포커스 트랩**: 열리면 패널로 포커스 이동 → Tab/Shift+Tab 이 패널 안에서만 순환(마지막→처음, 처음→마지막), 패널 밖에 포커스가 있으면 Tab 이 첫 컨트롤로 끌어옵니다. 닫히면 포커스가 트리거 버튼으로 돌아가고 `visibility: hidden` + `inert` 로 다이얼로그 컨트롤이 탭 순서에서 빠집니다
- 열려 있는 동안 배경 페이지(`#mdPage`)는 `inert`
- **실시간 A11y & Spec 스트립**: `role="dialog" · aria-modal="true"` · `aria-labelledby="mdTitle"` · State(Open/Closed) · Placement · Motion(duration/easing) · Focus trap(`Trapped · N stops` / `Inactive · page`)

### 6. 컨트롤 · 내보내기 · 프리셋
- 사이즈 `SM 360 / MD 460 / LG 620`, corner radius `0–28` 슬라이더 + 빠른 칩(Sharp/4/8/14/22/28), 강조색 스와치 9종 + HEX 입력 + 컬러 피커(휘도 기반 `ink` 자동 대비)
- 라이트/다크 스튜디오 테마(`data-theme` 를 `<html>` 에도 적용, `localStorage` 유지)
- **CSS** — `buildModalCSS(S, false)` 그대로(`:root` 토큰 + overlay/backdrop/panel + 배치 4종 + 바디 블록 + 버튼 + 룩별 강조 규칙 + reduced-motion)
- **Tailwind** — `tailwind.config.js` extend 블록 + 유틸리티 클래스 `Modal` · `DemoModal`(`data-[open=true]:` · `group-data-[open=true]:` 변형, `backdrop-blur-[6px]`)
- **React TSX** — `MODAL_CSS`(CSS 탭과 **바이트 단위 동일**) + `Modal`(Escape·포커스 트랩·백드롭 클릭·`role="dialog"`/`aria-modal`/`aria-labelledby`) + 현재 시나리오 본문 JSX가 들어간 `DemoModal`
- 복사 버튼(클립보드) · 파일 다운로드(`modal.css` / `modal.tailwind.tsx` / `Modal.tsx`)
- **My Presets**: 이름을 붙여 저장 · 불러오기 · 삭제(`localStorage`), 새로고침 후 상태(배치·열림 여부 포함)·테마·프리셋 복원
- 단축키: `1–6` 시나리오 · `O` 열기/닫기 · `Space` 토글(버튼 포커스가 아닐 때) · `R` 리플레이 · `T` 테마 · `C` 코드 복사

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
index.html   # 단일 파일: 앱 셸 CSS + 페이지/스테이지 크롬 CSS + 데이터 + 토큰 + buildModalCSS() + export + 앱 로직
README.md    # 이 문서
CLAUDE.md    # Claude Code용 구조·확장 메모
preview.png  # 3200×2056 대표 스크린샷 (DPR 2)
```

## 검증 결과 (Playwright Chromium, `file://` 로드)
- **187 / 187 자동 체크 통과** (`verify.py`, 2026-12-28)
  - **A. 로드·레이아웃 (30)** — 콘솔·페이지 에러 0, 외부 요청 0, Inter·JetBrains Mono 로드, 1600×1028 좌·우 레일 내부 스크롤 0, 가로 오버플로 0, 기본 상태, 928px 스테이지 안 460px 센터 다이얼로그, 백드롭 rgba(10,37,64,0.45)+blur(6px), role/aria-modal/aria-labelledby/aria-describedby, 페이지 inert, 스펙 스트립 6칸(잘림 0), 열림 시 포커스 이동 없음
  - **B. 단일 출처 CSS (19)** — 라이브 CSS(`#mdStage` 스코프) === `buildModalCSS(S,true)`, 스코프 제거 === CSS 탭, React `MODAL_CSS` === CSS 탭(바이트 일치), 괄호·주석 균형, 셀렉터 20종, 배치 규칙, reduced-motion 미디어, 토큰, Tailwind/React export 필수 요소, `cleanState()` 검증
  - **C. 시나리오 6종 (21)** — 제목·푸터 버튼(라벨·클래스)·본문·배경 페이지, mobileShare의 `aria-describedby` 제거, 핸들 바(바텀에서만 표시)
  - **D. 배치 4종 (12)** — 실측 지오메트리(센터 정렬/폭, 드로어 우·좌 접합, 바텀 접합)·모서리 반경 방향·메타/스펙 갱신·닫힘 transform(우 +104%, 좌 −104%, 바텀 +104%, 센터 scale .96)
  - **E. 룩 6종 (28)** — 강조색·반경·서피스·보더 두께·푸터 버튼 색, Soft Frost `blur(22px) saturate(1.5)`, Neo-Brutal 하드 섀도·제목 800·× 2px 보더, Editorial 세리프 제목, Linear 다크 제목색
  - **F. 모션·열기/닫기 (19)** — 3종 duration/easing 실측, 스펙·곡선·상태, reduced-motion 시뮬레이션 ON/OFF, Replay(닫힘→열림)·R, Escape 닫힘+포커스 복귀, 닫힘 시 inert/aria-hidden/visibility hidden, O·Space·툴바 토글
  - **G. 백드롭·옵션 (10)** — dim 70/0 실측, blur 12/0 실측, 백드롭 클릭 닫힘/무시, close-on-backdrop OFF에서도 Escape 닫힘, close × 토글(포커스 스톱 수 13→12)
  - **H. 인터랙션·접근성 (14)** — 필터 칩 `data-on`/`aria-pressed`, 링크 복사(클립보드 실값), 액션 행, 스위치, Cancel/Delete/한국어 결제·취소 피드, Tab 8회 트랩 유지, Shift+Tab·Tab 랩, 패널 밖 포커스 끌어오기, 닫힘 상태 Tab 자유
  - **I. 내보내기 UI (8)** — 탭 전환, 복사(클립보드 = 코드), `modal.css`/`modal.tailwind.tsx`/`Modal.tsx` 다운로드 일치, `C` 단축키, 룩·모션 변경 시 코드 박스 갱신
  - **J. 프리셋·저장 (11)** — 빈 이름 거부, 저장/목록/localStorage, 새로고침 복원(상태·테마·프리셋), 적용·삭제, 다크 테마 토글·유지, `1–6` 단축키, 입력 중 단축키 미발동
  - **K. 조합 매트릭스 (1)** — 6 시나리오 × 4 배치 × 6 룩 × 3 모션 = **432 조합** 전부 상태/타이틀/토큰/reduced CSS 일관성
  - **L. 반응형 (8)** — 1024×900(2열 레일, 드로어 높이), 390×844(1열·스테이지 560px·패널 내부 적합·스펙 2열·Escape), **26개 폭 × 5 시나리오/배치 = 130회** 스윕 가로 오버플로 0
  - **M. 최종 (6)** — 전 과정 콘솔·페이지 에러 0, 외부 요청 0, blob 요청 ≤ 3(다운로드), 1600 레이아웃 복원, 외부 http 리소스 속성 없음, 최종 상태 = 기본값
- 다운로드 산출물(기본 상태 기준): `modal.css` 17,968 B · `modal.tailwind.tsx` 7,414 B · `Modal.tsx` 24,401 B
