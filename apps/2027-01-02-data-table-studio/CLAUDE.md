# CLAUDE.md — Data Table & Filter Grid Studio (Day 31)

이 문서는 Claude Code에서 이 앱을 이어서 확장할 때를 위한 구조·규약·다음 아이디어 메모입니다.

## 한눈에 보기
- **단일 파일** `index.html` 하나로 동작합니다 (외부 빌드·CDN·네트워크 요청 0). `file://` 에서 완전 동작.
- 구성: `[앱 셸 CSS]` + `[스테이지 크롬 CSS]` + `[HTML 골격]` + `<script>`(Basics → Data → Tokens/`buildTableCSS()` → export 3종 → 상태/모델/렌더/이벤트 → `window.__dt` 테스트 훅).
- Inter·JetBrains Mono는 woff2 서브셋을 base64로 심어 `@font-face`로 주입합니다(`INTER_B64`, `JB_B64` → `injectFonts()`).
- 검증 스크립트: `/workspace/.tmp/day31/verify.py` (**909 체크**), `smoke.py`, `gallery.py`, `shots.py`, `final_shot.png`.
- 소스 빌드: `.tmp/day31/part1.html`(아니고 `build.py` 가 `day30/part1.html`의 공통 셸 구간 + `css_a.css`/`css_b.css`/`css_resp.css` + `body.html` + `app_a.js`/`app_b.js`/`app_c.js` 를 합쳐 `index.html` 생성, 폰트 base64 치환 `__INTER__`/`__JB__`).

## 핵심 불변식 (깨면 안 되는 것)
1. **단일 출처 CSS**: `buildTableCSS(S, live)` 하나가 세 곳을 만든다.
   - `live = true` → `#dtStage` 스코프로 `<style id="liveDtCss">` 에 주입(스테이지 라이브 CSS). `.dt-page` 크롬(앱 바·헤더)은 셸 CSS 에 있고 `#dtStage` 의 `--dt-*` 토큰을 상속받는다.
   - `live = false` → CSS 탭 내용(`:root` 토큰 + 비스코프 `.dt-*` 규칙).
   - React export의 `TABLE_CSS` 템플릿 리터럴 = `safeTpl(buildTableCSS(S, false))` → **CSS 탭과 바이트 단위 동일**.
   - 라이브/export 차이는 `#dtStage ` 접두사와 `:root` 대신 `#dtStage` 뿐이다. `@media (max-width:760px)`·`@media (prefers-reduced-motion)` 규칙은 같은 빌더 안에 있고 `P` 접두사로 자동 스코프된다.
   - **CSS 주석 함정**: 헤더 주석은 `out.push('/* Data Table & Filter Grid Studio — Day 31');`(여는 `/*` 만) + 다음 줄 끝에 ` */` 로 닫아야 한다. 첫 줄에 `*/` 를 붙이고 다음 줄을 그냥 `Look: … */` 로 두면 그 줄이 주석 밖 텍스트가 되어 **바로 뒤 `#dtStage{토큰}` 규칙 전체가 파서에서 버려진다** (Day 31에서 실제로 겪음: 스타일이 하나도 안 먹고 셸 CSS 변수만 보임). 확인법: `document.getElementById('liveDtCss').sheet.cssRules[0].selectorText === '#dtStage'`.
   - 새 스타일은 반드시 `buildTableCSS()` 안에만 추가하고, 셸 CSS 클래스(`.scn/.lay/.look/.den/.colchip/.spec/.feed/...`)와 겹치지 않게 한다. 셸에는 `.dt-page [hidden]{display:none !important}` 한 줄만 예외.
   - CSS에는 백틱·`${`·`</script>`를 넣지 않는다.
2. **토큰은 `--dt-*` 접두사**: `tokensFor(S)` 가 룩·강조색·밀도·radius에서 모든 토큰을 계산한다.
   - `--dt-font / --dt-head-font / --dt-mono / --dt-fw` · `--dt-canvas / --dt-canvas-grad / --dt-surface / --dt-surface2 / --dt-hover / --dt-head-bg` · `--dt-ink / --dt-ink2 / --dt-muted / --dt-line / --dt-line-strong` · `--dt-accent / --dt-accent-ink / --dt-accent-soft` · `--dt-ok|warn|bad`(+`-soft`)
   - `--dt-border-w / --dt-radius / --dt-card-shadow / --dt-elev / --dt-blur` · `--dt-row-h / --dt-head-h / --dt-pad-x / --dt-fs / --dt-head-fs / --dt-card-gap / --dt-min-w` · `--dt-dur / --dt-ease`
   - 밀도: compact(32/28/10/11/9/5) · default(42/32/12/12.5/9.5/7) · comfy(52/36/14/13.5/10/9) = rowH / headH / padX / fs / headFs / cardGap
   - **radius 0–20**: 스크롤 카드 `--dt-radius` 그대로, 칩·배지 `min(var(--dt-radius), 999px)`, 카드 행 모서리 `min(var(--dt-radius), 12px)`, 버튼류 `min(…, 10px / 9px / 7px)`. 룩별 기본 radius: Stripe 10 · Linear 8 · Vercel 6 · Soft 14 · Neo-Brutal 3 · Editorial 4.
   - **contrast ink**: `lumOf(accent) > 0.28 ? '#111111' : '#ffffff'` — 강조색 채움(활성 칩·페이지 버튼·벌크 CSV 버튼) 위 글자색.
   - `--dt-min-w = max(560, 보이는컬럼수 × 118)px` — 390px 에서 표만 내부 가로 스크롤되게 하는 장치.
3. **컴포넌트 경계**: 스테이지 페이지는 `.dt-page[data-layout][data-density][data-sticky][data-checkboxes][data-pagination][data-hover]` → `.dt-top`(앱 바) + `.dt-body > .dt-inner > .dt-head`(셸 CSS) + `.dt-app`(빌더 CSS) → `.dt-toolbar` · `.dt-bulk` · `.dt-scroll > table.dt-table` · `.dt-foot`. React export의 `DataTable` 은 `.dt-page` 루트와 같은 `data-*` 속성을 달고 `.dt-app` 이하를 그대로 렌더한다.
4. **상태 `S`** (`cleanState()` 로 항상 정규화, localStorage `dts.state.v1`):
   `scenario · layout(clean|zebra|bordered|cards) · look(0–5) · density(compact|default|comfy) · radius · accent · pageSize(5|8|10) · sticky · checkboxes · pagination · hover · hidden[] · query · filter · sortKey · sortDir · page · selected[]`.
   프리셋은 `dts.presets.v1`(최대 12), 테마는 `dts.theme.v1`.
5. **데이터 모델**: `SCENARIOS[scenario].columns = [{ key, label, type }]`, `rows = [{ id, ...values }]`, `fkey`(상태 컬럼 키), `filters = [{key,label}]`, `sort = {key,dir}`.
   - 셀 값 타입: 문자열(text·mono·date·time) / 숫자(money·num·pct) / `{ label, tone }`(badge) / `{ label, tone }`(method·code) / `{ name, init, hue }`(person) / 상태·코드 값은 필터용 `f` 키를 함께 가진다(`{ label:'Paid', tone:'good', f:'paid' }`).
   - 새 시나리오/컬럼을 추가하면 `SCEN_ORDER` 와 `SCENARIOS` 만 늘리면 된다. 컬럼 `type` 이 새로우면 `cellHtml()`·`cellDisplay()`·`exportReact()/exportTailwind()` 의 `cell` 렌더러를 함께 추가.
   - `filteredRows()` → `sortedRows()` → `viewModel()`(페이지네이션) 파이프라인. 정렬 동점은 `id` 순, 문자열은 `localeCompare(lang, {numeric:true})`.
6. **렌더 파이프라인**: `afterChange({rebuild, scrollTop})` → `applyLiveCSS()` → `renderPage()`(전체 HTML, 시나리오 전환·Reset·프리셋 적용 때) 또는 `updateDynamic()`(칩·벌크 바·thead/tbody·헤더 체크박스 indeterminate·footer·spec·code). 검색 입력 중에는 `setQuery()` → `updateDynamic()` 만 돌아 입력 포커스가 유지된다.
   - 검색창 값을 바꾸는 동작(Reset·프리셋 적용·시나리오 전환)은 반드시 `rebuild: true` 로 `pageHtml()` 의 `value` 를 다시 그려야 한다.
   - 헤더 전체 선택 체크박스의 `indeterminate` 는 innerHTML 교체 후 JS 로 다시 설정한다(`updateDynamic`).

## 스테이지 크롬(셸 CSS, 토큰 사용)
- `.dt-page`(절대 배치, `--dt-canvas`/`--dt-canvas-grad`), `.dt-top/.dt-logo/.dt-nav/.dt-avtop`(앱 바), `.dt-body > .dt-inner`(max-width 830px, padding 14/22/12, gap 9), `.dt-head/.dt-kicker/.dt-h1/.dt-sub`.
- `.dt-page [hidden]{display:none !important}` — `.dt-bulk{display:flex}` 이 UA `[hidden]` 을 덮지 못하게.
- 반응형: ≤1180px 세로 흐름(.center 86vh·min 700), ≤760px 1열(.stage 70vh·min 520, `.dt-inner` 여백 축소), ≤560px `.dt-nav` 숨김.

## 테스트 훅 (`window.__dt`)
`state` · `SCENARIOS/LOOKS/LAYOUTS/DENSITIES/PAGE_SIZES` · `cleanState` · `patch(cfg)` · `applyScenario/applyLayout/applyLook/setDensity/setPageSize/setRadius/setAccent/setOption` · `setQuery/setFilter/toggleSort/setRowSelected/toggleRow/selectAllPage/clearSelection/setPage/gotoPage/toggleColumn/resetView/exportCSV` · `filteredRows/sortedRows/viewModel/selectedRows/visibleCols/csvText` · `css()/liveCss()/liveCssText()/code(kind)/toggleTab` · `savePreset/applySavedPreset/deleteSavedPreset/presets` · `feed()/flashFeed` · `setTheme/toggleTheme`.
`patch({scenario:…})` 는 시나리오가 바뀌면 hidden·query·filter·정렬·page·selected 를 새 시나리오 기본값으로 채운다(명시한 필드는 존중). `look` 만 바꿀 때는 accent/radius 를 함께 넘겨야 UI 클릭(`applyLook`)과 같은 결과가 된다.

## 다음 확장 아이디어
- **그룹 헤더 행**: `groupBy` 컬럼(예: 상태·구분)으로 섹션 헤더 + 접기(`aria-expanded`)를 테이블 안에 넣기 — `viewModel()` 의 `rows` 를 그룹 배열로 바꾸고 `bodyHtml()` 에서 `tr.dt-group` 렌더.
- **컬럼 리사이즈·드래그 순서 변경**: `<colgroup>` + `col-resize` 핸들, `S.colOrder` 를 `visibleColsOf()` 에 반영.
- **인라인 셀 편집**: `td[contenteditable]` 또는 더블클릭 편집 + `aria-invalid`, 편집 시 CSV 에 반영.
- **필터 빌더**: 상태 칩 외에 숫자 범위(금액 ≥)·날짜 범위 필터 추가.
- **정렬 3단계**: asc → desc → none(원래 순서) 토글, 다중 정렬(Shift+클릭).
- **가상 스크롤**: 1,000행 이상일 때 `IntersectionObserver` 로 tbody 윈도잉.
- **테마 연동 코드**: export CSS 에 `[data-theme="dark"]` 토큰 블록을 함께 생성해 앱이 다크 모드를 켜면 테이블도 전환되게.
