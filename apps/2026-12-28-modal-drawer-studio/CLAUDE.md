# CLAUDE.md — Modal & Drawer Studio (Day 26)

이 문서는 Claude Code에서 이 앱을 이어서 확장할 때를 위한 구조·규약·다음 아이디어 메모입니다.

## 한눈에 보기
- **단일 파일** `index.html` 하나로 동작합니다 (외부 빌드·CDN·네트워크 요청 0).
- 구성: `[앱 셸 CSS]` + `[가짜 페이지/스테이지 크롬 CSS]` + `[HTML 골격]` + `<script>`(데이터 → 토큰 → `buildModalCSS()` → export 3종 → 상태/렌더/이벤트 → `window.__md` 테스트 훅).
- Inter·JetBrains Mono는 woff2 서브셋을 base64로 심어 `@font-face`로 주입합니다(`INTER_B64`, `JB_B64` → `injectFonts()`).
- 테스트·스크린샷은 Playwright Chromium (`file://`로 열어 검증). 검증 스크립트는 워크스페이스 `.tmp/day26/verify.py`(187 체크), `finalshot.py` 참고.
- 소스 빌드: `.tmp/day26/part1.html`(헤드·CSS·body) + `app.js` 를 `build.py` 가 합쳐 `index.html` 생성(폰트 base64 치환 `__INTER__`/`__JB__`).

## 핵심 불변식 (깨면 안 되는 것)
1. **단일 출처 CSS**: `buildModalCSS(S, live)` 하나가 세 곳을 만든다.
   - `live = true` → `#mdStage` 스코프로 `<style id="liveMdCss">`에 주입(스테이지 라이브 CSS). `#mdStage` 안의 가짜 페이지(`.md-page`)도 같은 토큰을 상속받는다.
   - `live = false` → CSS 탭 내용.
   - React export의 `MODAL_CSS` 템플릿 리터럴 = `safeTpl(buildModalCSS(S, false))` → **CSS 탭과 바이트 단위 동일**. `exportReact()`가 ``export const MODAL_CSS = `…`;`` 를 **한 줄에서** 조립하므로 템플릿 값 앞뒤에 개행이 붙지 않는다(여러 줄로 쪼개면 `\n` 2바이트가 붙어 비교가 깨짐).
   - 헤더 주석 문구는 live/export 가 **같아야** 한다(예전처럼 `(S, true)`/`(S, false)` 를 주석에 넣으면 de-scope 비교가 1줄 어긋남). 모든 주석은 `/* … */` 로 닫고, `/*` 수 == `*/` 수를 검증한다.
   - 라이브 CSS와 export CSS 차이는 ① 스코프 접두사(`#mdStage `, `:root` 대신 `#mdStage`) ② 맨 끝 `#mdStage[data-reduced="1"] …{transition:none}` 1줄뿐이어야 한다(`norm_css()`로 비교).
   - 새 스타일은 반드시 `buildModalCSS()` 안에만 추가하고, 앱 셸 CSS(part1.html 의 chrome)와 클래스가 겹치지 않게 한다.
   - CSS에는 백틱·`${`·`</script>`를 넣지 않는다(템플릿 리터럴 안전성).
2. **토큰은 `--md-*` 접두사**: `tokensFor(S)`가 룩·강조색·사이즈·모션·backdrop(dim/blur)에서 모든 토큰을 계산한다.
   - `--md-dim: rgba(<look.dimRgb>, dim/100)` · `--md-blur: Npx` · `--md-surface-blur: none | blur(22px) saturate(1.5)`(Soft Frost)
   - `--md-w / --md-drawer-w / --md-sheet-w` = SM 360/300/420 · MD 460/380/520 · LG 620/480/640
   - `--md-danger*`(파괴적 경고·danger 버튼) · `--md-close-bg/fg` · `--md-ghost-bg`
   - 룩별 강조 규칙(Neo-Brutal 하드 섀도·× 2px 보더·제목 800, Editorial 제목 600)은 빌더 끝의 `if (L.key === …)` 블록에서 규칙으로 추가한다.
3. **열림/닫힘은 `data-open` + `visibility`**:
   - `.md-root{pointer-events:none; visibility:hidden; transition:visibility 0s linear var(--md-dur)}`
   - `.md-root[data-open="true"]{pointer-events:auto; visibility:visible; transition:visibility 0s}`
   - `visibility: hidden` 이 닫힌 다이얼로그 컨트롤을 탭 순서에서 빼 주므로 별도 `inert` 없이도 키보드가 안전하다(앱은 추가로 `mdRoot.inert`+`aria-hidden` 도 건다).
   - 배치별 닫힘 transform: center `translateY(16px) scale(.96)` · right `translateX(104%)` · left `translateX(-104%)` · bottom `translateY(104%)`, 열림은 `transform: none`.
   - 모서리: right `radius 0 0 radius` · left `0 radius radius 0` · bottom `radius radius 0 0` · center 전체.
   - `Instant Snap`은 `--md-dur: 0ms` + `linear` — 규칙은 공유하고 토큰만 바꾼다.
4. **ARIA/포커스**:
   - 패널: `.md-panel` 에 `role="dialog" aria-modal="true" aria-labelledby="mdTitle"` (+ 설명이 있는 시나리오만 `aria-describedby="mdDesc"`). 시나리오 전환 시 `renderModal()` 이 `aria-describedby` 를 제거/재설정한다.
   - 열림: `mdPage` 에 `inert`, `mdRoot` 에서 `inert`/`aria-hidden` 제거. 닫힘: 반대 + 포커스는 `#btnOpenToggle` 로 복귀.
   - `setOpen(true)` 만이 패널로 포커스를 옮긴다(`mdPanel.focus()`). `afterChange()`(시나리오·룩·모션 변경 등)는 레일 컨트롤에서 작업 중인 사용자의 포커스를 뺏지 않도록 포커스를 건드리지 않는다. 첫 로드도 포커스를 훔치지 않는다.
   - 전역 keydown: Escape → 열려 있으면 닫기(입력창 안이어도), Tab → 열려 있으면 트랩(패널 밖 포커스는 첫 컨트롤로, Shift+Tab 은 첫 컨트롤/패널에서 마지막으로, Tab 은 마지막에서 처음으로). 그 다음 단축키(`T` `O` `Space` `R` `C` `1–6`).
   - `Space` 는 포커스가 버튼/링커 안일 때 네이티브 클릭에 양보한다. `focusables()` 는 `offsetParent !== null` 로 필터(닫힘 상태면 빈 배열).
   - 스펙 스트립의 `Focus trap` 문구는 `updateTrapSpec()` 이 `Trapped · N stops` / `Inactive · page` 로 갱신(포커스 스톱은 시나리오·close × 토글에 따라 3~13).
5. **배치·옵션 상태 반영 경로**:
   - `renderPage()` (`pageHtml(scenario)`) + `renderModal()` (`blocksHtml(scenario.body)`) 는 `afterChange({rebuild:true})` 에서만 다시 그린다(시나리오 전환, showClose 토글, 프리셋 적용, setState).
   - 룩·배치·사이즈·모션·accent·radius·dim·blur 는 토큰·`data-*`·`<style id="liveMdCss">` 만 갱신하므로 재빌드하지 않는다.
   - 배치는 `.md-root[data-placement]` 로 CSS 가 갈리고, 핸들 바는 `[data-placement="bottom"] .md-handle{display:flex}` + 시나리오 `handle:true`(mobileShare) 조합으로만 보인다.
6. **룩 연결**: `applyLook(i)` 는 `LOOKS[i].accent` 와 `LOOKS[i].sigRadius` 를 함께 세팅한다(Stripe 14 · Linear 12 · Vercel 8 · Frost 22 · Brutal 4 · Editorial 6). `contrastInk(hex)` 는 상대휘도 > 0.28이면 `#111111`(Neo-Brutal `#ff5941`), 아니면 `#ffffff`.
7. **리플레이(`replayDialog`)**: 열림 → 닫고 `(reduce ? 0 : dur) + 140ms` 뒤 다시 연다. 그 사이 조작이 있으면 `cancelReplay()` 가 `replayToken` 을 올려 예약된 열림을 취소한다. 닫힌 상태에서 누르면 바로 열기만 한다.
8. **본문 블록은 데이터 → 두 갈래 렌더**:
   - 스테이지: `blocksHtml(blocks)` — `p / warn / rows / note / field / select / switch / checks / chips / range / contacts / linkbox / actions / summary / pay`
   - export: `jsxBlocks(blocks)` — 같은 데이터를 React JSX로 생성(`Icon` 컴포넌트로 link·chat·bookmark·flag·card·alert).
   - 블록 타입을 추가하면 `blocksHtml` · `jsxBlocks` · `buildModalCSS()`의 블록 CSS 세 곳을 함께 추가할 것.
   - 칩·링크 복사·액션 행·스위치·푸터 버튼은 `mdRoot` 위임 클릭 핸들러(`data-act` / `data-copy` / `.md-chip`)에서 처리한다.
9. **가짜 페이지(`pageHtml`)는 앱 전용**: `.pg-*` 클래스는 `part1.html` 의 앱 CSS에만 있고 export CSS에는 없다. 색·보더는 `var(--md-*)` 토큰을 쓰므로 룩을 바꾸면 페이지도 함께 바뀐다(`pg-kind`: projects · shop · mobile · article · checkout).
10. **다운로드 파일명**: `modal.css` / `modal.tailwind.tsx` / `Modal.tsx` (`DL_NAME`). Tailwind export는 현재 배치의 닫힘 transform·폭을 클래스 상수(`panelPos`)에, 치수는 임의값(`w-[460px]`, `backdrop-blur-[2px]`, `rounded-[8px]`)에 구워 넣는다.

## 상태 스키마 (`S`, `cleanState()` 참고)
```js
{
  scenario: 'deleteConfirm' | 'createProject' | 'filterDrawer' | 'mobileShare' | 'cookiePrivacy' | 'korean',
  placement: 'center' | 'right' | 'bottom' | 'left',
  look: 0..5,                 // 0 Stripe Clean … 5 Editorial Paper
  motion: 'spring' | 'smooth' | 'snap',
  size: 'sm' | 'md' | 'lg',   // 다이얼로그 360 / 460 / 620
  radius: 0..28,              // px (기본값 = 룩 sigRadius)
  accent: '#rrggbb',
  dim: 0..80,                 // backdrop dim %
  blur: 0..20,                // backdrop blur px
  closeBackdrop: bool,        // true = 백드롭 클릭으로 닫힘
  showClose: bool,            // 헤더 × 버튼
  reduce: bool,               // prefers-reduced-motion 시뮬레이션
  open: bool                  // 다이얼로그 열림 상태(기본 true)
}
```
저장 키: `mds.state.v1`, `mds.presets.v1`(최대 12개), `mds.theme.v1`(light/dark).
내보내기 파일: `modal.css` / `modal.tailwind.tsx` / `Modal.tsx`.

## 코드 지도 (`<script>` 섹션)
| 섹션 | 내용 |
| --- | --- |
| 1. Basics | `$`, `esc`, `hexA`, `lumOf`, `contrastInk`, `sq`(TSX 문자열 이스케이프), `escAttr`, 클립보드/다운로드 |
| 2. Data | `ICON_PATHS`(시나리오 타일·본문 아이콘) · `SIZES` · `PLACEMENTS` · `MOTIONS` · `LOOKS`(토큰) · `OPTS` · `SCENARIOS`(제목·본문 블록·푸터·피드 메시지) |
| 3. Engine | `tokensFor(S)` → `buildModalCSS(S, live)` |
| 4. Export | `jsxBlocks`, `exportTailwind(S)`, `exportReact(S)`, `codeOf(kind)` |
| 6. State | `cleanState`, `loadPresets`, `savePresets` |
| 7–8. DOM/빌더 | `buildScenarioTiles`, `buildPlcGrid`(미니 배치 다이어그램), `lookPreview`(미니 다이얼로그 썸네일), `buildMotGrid`, `buildToggles`, `buildSwatches` |
| 9. Stage | `pageHtml`, `blocksHtml`, `renderPage`, `renderModal`, `focusables`, `updateTrapSpec`, `syncOpen` |
| 10. Open/Close | `setOpen`, `toggleOpen`, `closeDialog`, `replayDialog`, `cancelReplay` |
| 11. Curve/Spec | `curvePoints`, `updateCurve`, `sweepCurve`, `updateSpec`, `flashFeed`, `applyLiveCSS`, `applyStageTheme` |
| 12–13. Controls/Actions | `syncControls`, `refreshCode`, `afterChange`, `applyScenario`, `applyPlacement`, `applyLook`, `setMotion/Size/Radius/Accent/Dim/Blur/Option/Reduce`, 프리셋, 복사/다운로드 |
| 14–15. Wiring/Init | 위임 클릭(백드롭·칩·복사·data-act), 탭/프리셋, 전역 키(Escape·Tab 트랩·단축키), `window.__md` 테스트 훅 |

## 내보내기 세부
- **React TSX**: `MODAL_CSS`(CSS 탭과 바이트 일치) → `ModalPlacement`/`MODAL_PLACEMENT`/`CLOSE_ON_BACKDROP`/`SHOW_CLOSE`/`SHOW_HANDLE` → `Icon`(`ICON_PATHS`) → `FOCUSABLE_SELECTOR` → `Modal`(useEffect 로 Escape·Tab 트랩·포커스 복귀, `role='dialog'`, `aria-modal='true'`, `aria-labelledby='md-title'`, 백드롭 onClick) → `DemoModal`(현재 시나리오의 title/description/footer + `jsxBlocks` 본문 JSX, `<style>{MODAL_CSS}</style>`).
- **Tailwind**: `tailwind.config.js` extend(colors `md-*` · borderRadius · boxShadow · transitionTimingFunction/Duration · fontFamily) → `Modal.tsx`(클래스 상수 `ROOT/BACKDROP/PANEL/CLOSE/HEAD/EYEBROW/TITLE/DESC/BODY/FOOT/BTN/BTN_PRIMARY/BTN_DANGER`, `group` + `data-[open=true]:`/`group-data-[open=true]:` 변형, `motion-reduce:transition-none`) → `DemoModal`.
- **CSS**: `:root` 토큰 + 규칙. 배치 4종·바텀 핸들·바디 블록 15종은 상태와 무관하게 모두 포함되고, 토큰·치수·transform·dim/blur·룩별 규칙만 현재 상태를 따른다.

## 다음 확장 아이디어
- 시나리오 문구·항목을 UI에서 직접 편집(현재는 `SCENARIOS` 데이터 고정) 및 커스텀 시나리오 1개 추가
- 스태킹 모달(첫 다이얼로그 위에 두 번째 확인 다이얼로그) + z-index 토큰
- 드로어 스와이프/드래그로 닫기(포인터 이벤트 + `translateX` 추적, 임계값 넘기면 `closeDialog`)
- `100dvh`·iOS 안전영역(`env(safe-area-inset-bottom)`) 바텀 시트 옵션
- 진입 시 배경 페이지 스크롤 락 데모(가짜 페이지를 실제로 스크롤 가능하게 만들어 `overflow:hidden` 비교)
- 모션에 `Fade` · `Zoom` 추가(토큰 `--md-dur/--md-ease` 공유, 닫힘 transform 토큰화)
- 내보내기에 `data-placement` 별 스토리/테스트(Playwright) 스니펫 추가
- 네이티브 `<dialog>` `showModal()` 출력 모드(포커스·백드롭을 브라우저에 맡기는 비교용)

## 검증 메모
- `.tmp/day26/verify.py` — **187개 체크**. `LD_LIBRARY_PATH=/workspace/.tmp/sysroot/usr/lib/x86_64-linux-gnu TMPDIR=/workspace/.tmp python3 verify.py`
- `.tmp/day26/finalshot.py` — 1600×1028 DPR 2 대표 스크린샷 → `downloads/daily-app-2026-12-28.png` & 앱 `preview.png`
- 유의: `box-shadow`·`color`·`opacity` 트랜지션(420ms)이 끝나기 전에 computed 값을 읽으면 중간값이 나온다(검증에서 420~560ms 대기). 패널의 `transition-duration` 은 두 속성(transform, opacity) 때문에 `'0.32s, 0.32s'` 처럼 콤마 목록으로 나온다.
- `.md-root` 는 `.stage` 의 1px 보더 안쪽(패딩 박스)을 덮으므로 스테이지 rect 와 정확히 같지 않다(폭 −2px). 지오메트리 비교는 ±2px 여유를 둘 것.
- 숨겨진 체크박스(`.md-switch input`)는 `.md-sw` 가 클릭을 가로채므로 검증에서는 `.md-switchrow .md-sw` 를 클릭한다(실사용자는 라벨 전체를 클릭).
- 이 리눅스 헤드리스 환경에서 Editorial Paper의 세리프 스택은 `Iowan Old Style → … → Noto Serif CJK KR` 중 잡히는 폰트로 렌더된다(검증은 font-family 문자열에 serif 포함 여부로 확인).
