# CLAUDE.md — Accordion & FAQ Studio (Day 25)

이 문서는 Claude Code에서 이 앱을 이어서 확장할 때를 위한 구조·규약·다음 아이디어 메모입니다.

## 한눈에 보기
- **단일 파일** `index.html` 하나로 동작합니다 (외부 빌드·CDN·네트워크 요청 0).
- 구성: `[앱 셸 CSS]` + `[스테이지 크롬 CSS]` + `[HTML 골격]` + `<script>`(데이터 → 토큰 → `buildAccordionCSS()` → export 3종 → 상태/렌더/이벤트 → `window.__af` 테스트 훅).
- Inter·JetBrains Mono는 woff2 서브셋을 base64로 심어 `@font-face`로 주입합니다(`INTER_B64`, `JB_B64` → `injectFonts()`).
- 테스트·스크린샷은 Playwright Chromium (`file://`로 열어 검증). 검증 스크립트는 워크스페이스 `.tmp/day25/verify.py`, `finalshot.py` 참고.

## 핵심 불변식 (깨면 안 되는 것)
1. **단일 출처 CSS**: `buildAccordionCSS(S, live)` 하나가 세 곳을 만든다.
   - `live = true` → `#afStage` 스코프로 `<style id="liveAfCss">`에 주입(스테이지 라이브 CSS)
   - `live = false` → CSS 탭 내용
   - React export의 `ACCORDION_CSS` 템플릿 리터럴 = `safeTpl(buildAccordionCSS(S, false))` → **CSS 탭과 바이트 단위 동일**
   - 새 스타일은 반드시 `buildAccordionCSS()` 안에만 추가하고, 앱 셸 CSS(`part1.html`의 스테이지 크롬)와 클래스가 겹치지 않게 한다.
   - 라이브 CSS와 export CSS 차이는 ① 스코프 접두사(`#afStage `, `:root` 대신 `#afStage`) ② 끝에 붙는 reduced-motion 시뮬레이션 1줄뿐이어야 한다(`norm_css()`로 비교).
   - CSS에는 백틱·`${`·`</script>`를 넣지 않는다(템플릿 리터럴 안전성).
   - **헤더 주석 닫힘 주의**: 주석은 `/* … */` 한 덩어리여야 한다. 라이브 모드에서는 "Single source" 줄 끝에서 `*/`로 닫고, export 모드에서는 Usage 줄 마지막에서 닫는다. 중간에 `*/`가 끼면 바로 뒤 `#afStage{…}` 토큰 블록이 통째로 버려진다(실제로 한 번 겪은 버그).
2. **토큰은 `--af-*` 접두사**: `tokensFor(S)`가 룩·강조색·사이즈·모션·아이콘에서 모든 토큰을 계산한다. 룩 필드에 `@accent` / `@accent-ink` / `@accent-soft` 플레이스홀더를 쓸 수 있고 첫 루프에서 치환된다. 룩별 강조색 파생값(열림 테두리·그림자·호버 등)은 `tokensFor()` 끝의 `if (L.key === …)` 블록에서 보정한다.
3. **열림/닫힘 모션은 `grid-template-rows: 0fr → 1fr`**:
   - `.af-panel{display:grid;grid-template-rows:0fr;transition:grid-template-rows var(--af-dur) var(--af-ease)}`
   - `.af-item[data-open="true"] > .af-panel{grid-template-rows:1fr}` · `.af-panel-in{overflow:hidden;min-height:0}`
   - 본문 `.af-body`는 `opacity 0 / translateY(-4px)` → 열림 시 `opacity 1 / none` (같은 dur/ease)
   - 아이콘 회전은 **SVG만** 돌린다: `.af-ico svg{transition:transform …}` → `.af-item[data-open="true"] .af-ico svg{transform:rotate(var(--af-ico-rot))}` (박스째 돌리면 Neo-Brutal/Soft의 아이콘 박스가 다이아몬드가 됨)
   - `Instant Snap`은 `--af-dur: 0ms`, `Spring Pop`은 380ms + 오버슈트 베지어. 모션별 분기는 토큰뿐이고 CSS 규칙은 공유.
4. **ARIA/키보드**: 헤더는 `<h2 class="af-h"><button class="af-head" id="af-h-{scenario}-{i}" aria-expanded aria-controls="af-p-{scenario}-{i}">`, 패널은 `.af-panel`에 `role="region" aria-labelledby="af-h-…"`. 닫힌 패널은 `inert` + `aria-hidden="true"`(열면 제거). `syncList()`가 이 속성들을 상태에서 다시 칠한다.
   - `ArrowDown/ArrowUp`은 `nextEnabledIdx()`(순환, `disabled` 건너뜀), `Home/End`는 `edgeEnabledIdx()`. `Enter/Space`는 네이티브 버튼 click → `toggleItem()`.
5. **열림 상태 규칙** (`toggleItem`):
   - Single-open: 열린 항목을 다시 누르면 (그것 하나만 열려 있을 때) 닫고, 아니면 `[i]`로 리셋(Expand all로 여러 개 열린 상태에서 헤더를 누르면 그 항목만 남김)
   - Multi-open: 토글 + 인덱스 정렬
   - `Expand all`은 Single-open에서도 모든 활성 항목을 연다(명시적 예외). `setOption('single', true)`일 때만 여러 개 열린 상태를 `[첫 항목]`으로 정리한다.
   - `cleanState()`는 `open` 배열을 필터·정렬만 하고 Single-open이라도 여러 개를 유지한다(Expand all 상태 저장/복원을 위해).
6. **리플레이(`replayToggle`)**: 현재 열림 목록을 기억 → 즉시 접고 `(reduce ? 0 : dur) + 140ms` 뒤 원래대로 연다. 그 사이 사용자 조작이 있으면 `cancelReplay()`가 `replayToken`을 올려 대기 중인 복원을 취소한다.
7. **룩-아이콘/강조색 연결**: `applyLook(i)`는 `LOOKS[i].sigIco`와 `LOOKS[i].accent`를 함께 세팅한다. 프리셋 적용·`setState()`는 저장값을 그대로 복원한다.
8. **대비 잉크**: `contrastInk(hex)`는 상대휘도 > 0.28이면 `#111111`, 아니면 `#ffffff`. Neo-Brutal의 `#ff5941` 위 글자가 어두워지고 `#6366f1`은 흰 글자가 된다.
9. **본문 블록은 데이터 → 두 갈래 렌더**:
   - 스테이지: `blocksHtml(blocks)` — `p / ul → .af-bullets / rows → .af-rows / steps → .af-steps(data-state) / tree → .af-tree(중첩 ul) / note → .af-note`
   - export: `jsxLines(blocks, tw, ind)` — 같은 데이터를 React JSX(`className`, tw=false) 또는 Tailwind 유틸리티(tw=true)로 생성. 블록 타입을 추가하면 두 함수와 `buildAccordionCSS()`의 블록 CSS를 함께 추가할 것.
   - 불릿 목록은 `.af-tree`(ul)와 충돌하지 않도록 `ul:not(...)` 대신 전용 클래스 `.af-bullets`를 쓴다.

## 상태 스키마 (`S`, `cleanState()` 참고)
```js
{
  scenario: 'saasFaq' | 'settings' | 'product' | 'order' | 'docs' | 'korean',
  look: 0..5,                 // LOOKS 인덱스 (0 Stripe Clean … 5 Editorial Paper)
  icon: 'plus' | 'chevron' | 'caret' | 'arrow',
  motion: 'grid' | 'spring' | 'snap',
  size: 'sm' | 'md' | 'lg',   // 헤더 최소 높이 40 / 48 / 56
  radius: 0..20,              // px
  accent: '#rrggbb',
  single: bool,               // true = Single-open, false = Multi-open
  flush: bool,                // true = Divided flush list, false = Separated cards
  disableLast: bool,          // 마지막 항목 disabled + aria-disabled
  reduce: bool,               // prefers-reduced-motion 시뮬레이션
  open: [0..n-1]              // 열린 항목 인덱스 (정렬)
}
```
저장 키: `afq.state.v1`, `afq.presets.v1`(최대 12개), `afq.theme.v1`(light/dark).
내보내기 파일: `accordion.css` / `accordion.tailwind.tsx` / `Accordion.tsx`.

## 코드 지도 (`<script>` 섹션)
| 섹션 | 내용 |
| --- | --- |
| 1. Basics | `$`, `esc`, `hexA`, `mixHex`, `lumOf`, `contrastInk`, `sq`(TSX 문자열 이스케이프), 클립보드/다운로드 |
| 2. Data | `ICON_PATHS`(시나리오 타일 아이콘) · `SIZES` · `ICONS`(회전각·path) · `MOTIONS` · `LOOKS`(토큰) · `OPTS` · `SCENARIOS`(항목·블록 데이터) |
| 3. Engine | `tokensFor(S)` → `buildAccordionCSS(S, live)` |
| 4. Export | `itemsOf`, `jsxLines`, `treeJsx`, `itemsJsx`, `exportTailwind(S)`, `exportReact(S)`, `codeOf(kind)` |
| 6. State | `cleanState`, `loadPresets`, `savePresets` |
| 7–8. DOM/빌더 | `buildScenarioTiles`, `lookPreview`(미니 아코디언 썸네일), `buildIcoGrid`(닫힘/열림 글리프 쌍), `buildMotGrid`, `buildToggles`, `buildSwatches` |
| 9. Stage | `blocksHtml`, `treeHtml`, `ensureOpen`, `buildList`, `syncList`, `nextEnabledIdx`, `edgeEnabledIdx`, `toggleItem`, `expandAll`, `collapseAll`, `toggleExpandAll`, `replayToggle`, `cancelReplay` |
| 10. Curve/Spec | `curvePoints`, `updateCurve`, `sweepCurve`, `updateSpec`, `flashFeed`, `applyLiveCSS`, `applyStageTheme`, `renderHero` |
| 11–12. Controls/Actions | `syncControls`, `refreshCode`, `afterChange`, `applyScenario`, `applyLook`, `setIcon/Motion/Size/Radius/Accent/Option/Reduce`, 프리셋, 복사/다운로드 |
| 13–14. Wiring/Init | 이벤트 바인딩, 전역 단축키(`T`/`E`/`R`/`C`/`1–6`), `window.__af` 테스트 훅 |

## 내보내기 세부
- **React TSX**: `ACCORDION_CSS` + `AccordionIcon`/`ACCORDION_ICON` + `ACCORDION_ITEMS`(현재 시나리오의 항목·본문 JSX) + `SINGLE_OPEN`/`DEFAULT_OPEN`(`S.open`의 id 목록) + `ICON_PATHS` + `AccordionIconSvg` + `enabledIndex`/`edgeIndex` + `Accordion` + `DemoAccordion`. 닫힌 패널은 `aria-hidden` + `{...(open ? {} : { inert: true })}`(React 19 타입 기준, 18에서는 `inert`를 any로 캐스팅).
- **Tailwind**: 파일 맨 위 주석 → `tailwind.config.js` extend 블록(colors/af-radius/fontFamily/boxShadow/transitionTimingFunction/transitionDuration) → `Accordion.tsx`. 클래스 상수(`LIST`, `ITEM`, `HEAD`, `Q`, `ICO`, `ICO_SVG`, `PANEL`, `BODY`…)가 현재 상태(flush 여부, border 두께 2px, 회전각, duration)를 반영한다. `group-data-[open=true]:` 변형을 위해 item에 `group`이 붙는다.
- **CSS**: `:root` 토큰 + 규칙 + flush 변형(`.af-list[data-flush="1"]`)은 상태와 무관하게 둘 다 들어가고, `--af-gap`·usage 주석의 `data-flush` 값만 현재 상태를 따른다.

## 다음 확장 아이디어
- 항목 편집(제목·본문 문구를 UI에서 직접 수정) 및 항목 추가/삭제·순서 변경
- 중첩 아코디언(부모-자식 열림 동기화) 또는 `exclusive` 그룹 여러 개
- `scrollIntoView` / `location.hash` 딥링크로 특정 항목 자동 열기
- `matchHeight` 대신 높이 자동(콘텐츠 변경 시) 측정이 필요한 경우 `grid-template-rows`는 이미 auto 높이를 따라가므로 그대로 동작
- 모션에 `Fade + Slide` 추가(토큰 `--af-dur/--af-ease` 공유, `.af-body` translate 값만 토큰화)
- FAQ 스키마(JSON-LD `FAQPage`) 생성 탭 추가 — `SCENARIOS[].items`에서 바로 뽑을 수 있음
- 룩별 아이콘 박스 모양(원·둥근 사각·없음)을 옵션으로 분리

## 검증 메모
- `.tmp/day25/verify.py` — 155개 체크. `LD_LIBRARY_PATH=/workspace/.tmp/sysroot/usr/lib/x86_64-linux-gnu TMPDIR=/workspace/.tmp python3 verify.py`
- `.tmp/day25/finalshot.py` — 1600×1028 DPR 2 대표 스크린샷 → `downloads/daily-app-2026-12-27.png` & 앱 `preview.png`
- 유의: `box-shadow`·`color` 트랜지션(0.18s)이 끝나기 전에 computed 값을 읽으면 중간값이 나온다(검증에서 280~340ms 대기).
- 이 리눅스 헤드리스 환경에는 세리프 시스템 폰트가 Chromium에 잡히지 않아 Editorial Paper의 제목이 FreeSans 폴백으로 보이지만, macOS에서는 Iowan Old Style → Georgia 세리프로 렌더된다.
