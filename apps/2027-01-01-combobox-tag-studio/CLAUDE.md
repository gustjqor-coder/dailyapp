# CLAUDE.md — Combobox & Tag Select Studio (Day 30)

이 문서는 Claude Code에서 이 앱을 이어서 확장할 때를 위한 구조·규약·다음 아이디어 메모입니다.

## 한눈에 보기
- **단일 파일** `index.html` 하나로 동작합니다 (외부 빌드·CDN·네트워크 요청 0). `file://` 에서 완전 동작.
- 구성: `[앱 셸 CSS]` + `[스테이지 크롬 CSS]` + `[HTML 골격]` + `<script>`(데이터 → 토큰 → `buildComboboxCSS()` → export 3종 → 상태/모델/렌더/이벤트 → `window.__cb` 테스트 훅).
- Inter·JetBrains Mono는 woff2 서브셋을 base64로 심어 `@font-face`로 주입합니다(`INTER_B64`, `JB_B64` → `injectFonts()`).
- 테스트·스크린샷은 Playwright Chromium (`file://` 로드). 검증 스크립트는 워크스페이스 `.tmp/day30/verify.py`(192 체크), `finalshot.py`, `gallery.py`, `smoke.py`.
- 소스 빌드: `.tmp/day30/part1.html`(헤드·CSS·body) + `app_a.js` + `app_b.js` + `app_c.js` 를 `build.py` 가 합쳐 `index.html` 생성(폰트 base64 치환 `__INTER__`/`__JB__`).

## 핵심 불변식 (깨면 안 되는 것)
1. **단일 출처 CSS**: `buildComboboxCSS(S, live)` 하나가 세 곳을 만든다.
   - `live = true` → `#cbStage` 스코프로 `<style id="liveCbCss">` 에 주입(스테이지 라이브 CSS). `#cbStage` 안의 가짜 페이지(`.dpg-*`)도 같은 토큰을 상속받는다.
   - `live = false` → CSS 탭 내용.
   - React export의 `COMBOBOX_CSS` 템플릿 리터럴 = `safeTpl(buildComboboxCSS(S, false))` → **CSS 탭과 바이트 단위 동일**.
   - 라이브 CSS와 export CSS 차이는 ① `#cbStage ` 스코프 접두사(`:root` 대신 `#cbStage`) ② `@media (max-width: 760px)` 안의 목록 높이 규칙 ③ 맨 끝 `#cbStage[data-reduced="1"] …{animation:none;transition:none}` 1줄뿐이어야 한다.
   - `@keyframes cb-scale-in` / `cb-drop-in` 은 스코프하지 않는다(live/export 동일 문자열).
   - 새 스타일은 반드시 `buildComboboxCSS()` 안에만 추가하고, 앱 셸 CSS(part1.html)의 클래스와 겹치지 않게 한다(`.cb-*` 는 빌더 전용, `.dpg-*` 는 가짜 페이지 전용, 셸은 `.scn/.lay/.look/.mot/.spec/.feed/...`). 셸에는 `.cb-root [hidden]{display:none !important}` 한 줄만 예외.
   - CSS에는 백틱·`${`·`</script>`를 넣지 않는다.
2. **토큰은 `--cb-*` 접두사**: `tokensFor(S)` 가 룩·강조색·사이즈·모션·radius에서 모든 토큰을 계산한다.
   - `--cb-font / --cb-head-font / --cb-mono / --cb-fw` · `--cb-canvas / --cb-canvas-grad / --cb-surface / --cb-surface2 / --cb-ink / --cb-ink2 / --cb-muted / --cb-line / --cb-line-strong` · `--cb-accent / --cb-accent-ink / --cb-accent-soft / --cb-mark-bg` · `--cb-ok|bad`(+`-soft`) · `--cb-border-w / --cb-radius / --cb-shadow / --cb-pop-shadow / --cb-blur`
   - `--cb-field-h / --cb-pad / --cb-fs / --cb-opt-h / --cb-opt-fs / --cb-chip-h / --cb-chip-fs / --cb-pop-pad / --cb-list-h` = SM(34/10/12.5/30/12/22/11/4/264) · MD(42/12/13.5/36/13/24/11.5/6/288) · LG(50/14/15/42/14/28/12.5/8/300)
   - `--cb-dur / --cb-ease` (모션 3종: smooth 220ms `cubic-bezier(.22,.61,.36,1)` · spring 300ms `cubic-bezier(.34,1.42,.64,1)` · snap 0ms `linear`)
   - **radius 0–24**: 필드는 `var(--cb-radius)` 그대로, 옵션·그룹은 `min(var(--cb-radius), 8px)`, 칩은 `min(…, 999px)`, 내 필드/팝은 `min(…, 10px)`. 기본 Stripe Clean r10 · Linear r8 · Vercel r6 · Soft Tint r14 · Neo-Brutal r3 · Editorial r4.
   - 룩별 강조 규칙(Vercel 활성 행 반전, Linear 왼쪽 레일, Editorial 세리프 제목/그룹)은 빌더 끝의 `if (L.key === …)` 블록에서 규칙으로 추가한다.
3. **레이아웃 4종은 `.cb-root[data-layout]` 로만 갈린다** (DOM 구조는 모든 레이아웃이 동일):
   ```
   .cb-root[data-layout][data-open][data-multi][data-look][data-size][data-motion][data-scenario]
     .cb-field#cbField
       span#cbLead.cb-lead (hidden)        ← 단일 선택: .cb-avatar / .cb-code
       span#cbChips.cb-chips (hidden)      ← 멀티: .cb-chip > span + button[data-cbact=chipx], .cb-more (+N)
       input#cbInput.cb-input[role=combobox]
       span#cbActions.cb-actions           ← button#cbClear.cb-clearbtn[data-cbact=clear] + .cb-chev
     .cb-pop#cbPop
       .cb-listbox#cbListbox[role=listbox]  ← .cb-group[role=group] > .cb-gh + .cb-opt[role=option] (+ .cb-create[role=option])
       .cb-foot#cbFoot > .cb-foot-l + .cb-foot-r[data-tone]
   ```
   - **single** (base): 한 줄, `overflow:hidden`, 두 번째 칩부터 `display:none` + `.cb-more{display:inline-flex}`.
   - **multi / grouped**: `.cb-field{flex-wrap:wrap; row-gap:4px; padding-block: calc(var(--cb-pad)*.42)}` — `.cb-chips{display:contents}` 라서 칩이 필드의 직접 flex 자식이 되어 자연스럽게 줄바꿈된다. input `min-width:72px`.
   - **grouped**: `.cb-gh` 스티키 헤더 + 왼쪽 2px 강조 레일 + 그룹 사이 4px 간격. 그룹이 있는 시나리오는 실제 4그룹, 평면 시나리오는 `groupedSections()` 가 Selected / All options 자동 그룹을 만든다.
   - **inline**: `.cb-root{width:260px; flex:0 1 260px}`, 필드 `min-height: calc(var(--cb-field-h) - 10px)`, `.cb-pop{right:auto; width:320px}`, ≤760px 에서 `width:100%`.
   - **≤760px 미디어**: `.cb-listbox{max-height: min(var(--cb-list-h), 212px)}` — 이 규칙이 없으면 390×844 스테이지 바닥에서 메뉴 푸터가 3px 잘린다.
4. **옵션 모델 (`app_b.js` 8번)** — 화면·스펙·export가 모두 같은 함수를 쓴다:
   - `allOptions(St)` = 시나리오 `options` + `St.created` 로 만든 커스텀 옵션(`id: 'new-' + slug(label)`, `custom: true`, `group: SC.groups ? '' : (SC.createGroup || 'Custom')`).
   - `matchesQuery(o,q)` = 검색어를 공백 토큰으로 나눠 `label + sub + code` 에 모두 포함(대소문자 무시).
   - `visibleOptions(St)` · `selOptions(St)` · `capReached(St)` · `isOptDisabled(o,St)` · `optNote(o,St)` · `canCreate(St)` · `navIds(St)` · `groupedSections(St)`.
   - `isOptDisabled`: ① 시나리오의 `o.disabled` ② `S.lastDisabled` 이고 시나리오 마지막 기본 옵션(미선택일 때) ③ 멀티에서 `S.maxTags` 이고 이미 `MAX_TAGS(4)` 개 선택됨(미선택 옵션만). **선택된 옵션은 절대 disabled 가 아니다**(칩 × 로 지울 수 있어야 함).
   - `navIds` = 보이는 옵션 중 비활성 제외 + (생성 가능하면) `CREATE_ID('__create')` — 키보드 이동·`aria-activedescendant`·Enter 대상의 단일 목록.
5. **DOM id 규칙**: 옵션 `id = domId(optId) = 'cbOpt-' + optId.replace(/[^a-zA-Z0-9_-]/g,'_')`, 생성 행은 `cbOpt-__create`. `aria-activedescendant` 는 열려 있고 `navIds` 에 포함될 때만 붙는다.
6. **하이라이트**: `hl(text, q)` 가 토큰을 길이순으로 정렬해 정규식 캡처 그룹으로 split → 홀수 조각을 `<mark>` 로. 라벨과 서브 모두 적용.
7. **상태 스키마 (`S`, `cleanState()` 참고)**
```js
{
  scenario: 'assignee' | 'tags' | 'country' | 'grouped' | 'creatable' | 'korean',
  layout: 'single' | 'multi' | 'grouped' | 'inline',   // 시나리오 prefLayout 이 기본
  look: 0..5,                                            // 0 Stripe Clean … 5 Editorial Paper
  motion: 'smooth' | 'spring' | 'snap',
  size: 'sm' | 'md' | 'lg',
  radius: 0..24,                                         // 룩 sigRadius 로 함께 잡힘
  accent: '#rrggbb',
  open: boolean, query: string, selected: string[], created: string[], active: string | null,
  maxTags: boolean, creatable: boolean, lastDisabled: boolean,  // 옵션 토글
  reduce: boolean                                        // prefers-reduced-motion 시뮬레이션
}
```
   - `localStorage`: `cbs.state.v1`(상태) · `cbs.presets.v1`(프리셋, 최대 12개) · `cbs.theme.v1`(스튜디오 테마).
   - `cleanState(raw)`: `selected` 는 시나리오 옵션 + `created` id 만 남기도록 검증, 단일 시나리오는 1개로 자름, `active` 는 항상 null 로 시작(다음 `afterChange()` 가 `navIds` 기준으로 첫 값/첫 선택값을 잡음). `creatable` 은 raw 에 없을 때만 `scenario === 'creatable'` 이면 true.
   - `applyScenario(key)`: `layout = SC.prefLayout`, `selected = SC.selected`, `created = []`, `query=''`, `open=true`, `creatable = (key === 'creatable')` 로 리셋.
   - `applyLook(i)`: `accent = L.accent`, `radius = L.sigRadius` 를 함께 잡음.
   - `__cb.patch(p)`: 시나리오가 바뀌면 `p.layout/selected/created/query` 를 명시하지 않은 필드는 새 시나리오 기본값으로 채운다(테스트 편의).
8. **렌더 파이프라인 (`app_c.js` 11번)**:
   - `afterChange({rebuild, scroll})`: ① 열려 있으면 `S.active` 를 `navIds` 로 검증 ② `applyLiveCSS()` ③ `rebuild` 면 `renderPage()`, 아니면 `syncRootAttrs() + syncField() + updateListEl()` ④ `syncStageChrome()` ⑤ `updateCurve()` ⑥ `refreshCode()` ⑦ `syncControls()` ⑧ `saveSoon()`.
   - **`syncField()` 는 input 요소를 교체하지 않는다**: `#cbLead`·`#cbChips`·`#cbActions` 의 innerHTML 만 갈고 input 은 value/placeholder/aria 속성만 동기화(포커스·IME 조합 보존).
   - 타이핑(`input` 이벤트)은 `updateListEl() + syncField() + syncControls()` 만 호출(`refreshCode` 생략, 열림 상태가 바뀔 때만 refresh).
   - `setQuery(q)` 는 테스트/외부용: query 설정 + open + active = 첫 `navIds`.
   - `openDropdown()` 은 query 를 비우고 active = 첫 선택된 옵션(없으면 첫 옵션). `closeDropdown()` 은 open=false·query=''·active=null.
   - **포커스와 열림**: `focusin`(input) 에서 닫혀 있으면 `openDropdown()`. 단일 선택 후 `focusInputQuiet(true)` 로 input 을 선택해 두면 다음 타이핑이 라벨을 대체한다(프로그램적 focus 중에는 `focusQuiet` 플래그로 focusin 재열림 차단).
   - `scrollActive()` 가 활성 옵션을 `scrollIntoView({block:'nearest'})`.
9. **이벤트 위임(모두 `cbPage`/`document` 에서)** — `renderPage()` 가 input 을 새로 만들어도 리스너가 유지된다:
   - `cbPage` click: `[data-cbact]`(chipx/clear) → `.cb-opt, .cb-create` → `#cbField`.
   - `cbPage` keydown: `#cbInput` 대상일 때 `↑↓ Home End Enter Esc Backspace Tab`. Enter 는 `e.isComposing` 이면 무시(한글 IME), 활성 옵션이 없으면 보이는 유일한 옵션 선택.
   - `cbPage` input: query 갱신 + open + active=첫 navId.
   - `document` pointerdown: `#cbRoot` 밖이면 닫기.
10. **다운로드 파일명**: `combobox.css` / `combobox.tailwind.tsx` / `Combobox.tsx` (`DL_NAME`).
11. **키보드(전역)**: INPUT/TEXTAREA/SELECT/contenteditable 은 무시. `T`, `R`(replayOpen), `C`, `1–6`. `e.metaKey||ctrlKey||altKey` 무시.
12. **테스트 훅 `window.__cb`**: `state`, `patch(p)`, `defaultState()`, `cleanState`, `tokens()`, `motion()`, `applyScenario/applyLayout/applyLook/setMotion/setSize/setRadius/setAccent/setReduce/setOption`, `openDropdown/closeDropdown/toggleOpen/setQuery/setActive/moveActive/choose/createFromQuery/clearAll/removeLastTag/replayOpen`, `options()/visible()/navIds()/selected()/canCreate()/capReached()/sections()`, `css()/liveCss()/liveCssText()/code(kind)/toggleTab(k)/codeKind()`, `savePreset/applySavedPreset/deleteSavedPreset/presets()`, `feed()`, `setTheme/toggleTheme`.
    - Playwright에서 `aria-disabled` 옵션을 “클릭 시도” 하려면 `pg.click(sel, force=True)` — 일반 클릭은 actionability 대기로 타임아웃된다.
    - 토글 체크박스는 `pointer-events:none` 이라 `label.tog` 를 클릭하거나 `change` 이벤트로 `setOption(key, bool)` 를 직접 호출.
    - `border-color/box-shadow/background-color` 에 `--cb-dur` 트랜지션이 걸려 있어 computed 스타일 비교는 300ms 이상 기다린 뒤에 한다(또는 `getPropertyValue('--cb-shadow')` 토큰 비교).
    - `[hidden]` 은 셸 CSS의 `.cb-root [hidden]{display:none !important}` 로 보장(`display:contents` 인 `.cb-chips` 도 숨겨짐).
    - `#cbStage` 의 `data-open` 은 라이브 CSS에 쓰지 않지만(오픈 규칙은 `.cb-root[data-open]`) 상태 미러링용으로 유지.

## 스테이지 크롬(셸 CSS, 토큰 사용)
- `.dpg-page`(absolute inset 0, column flex) · `.dpg-top`(46px 앱 바) · `.dpg-body`(flex:1, overflow visible — 드롭다운이 페이지 밖으로 나가지 않도록 스크롤 컨테이너를 두지 않음) · `.dpg-inner`(max-width 780, padding 22 28) · `.dpg-kicker/h1/sub` · `.dpg-form`(라벨 + `.cb-root`) · `.dpg-form.bar`(inline 레이아웃용 가로 툴바) · `.dpg-help` · `.dpg-meta`(`.dpg-note` 배지) — 모두 `var(--cb-*)` 로 칠해 룩 변경이 페이지까지 따라온다.
- 1600×1028 기본 상태에서 `.dpg-inner` 내용 + 메뉴(최대 288px 목록)가 스테이지(약 780px) 안에 들어온다. 옵션을 크게 늘리면 `--cb-list-h` 가 목록을 스크롤하므로 안전.
- ≤760px: `.stage{height:70vh;min-height:520px}`, `.spec` 2열, `.dpg-inner` padding 축소.
- 실측 스펙(`specControl`)은 `#cbField` 의 `offsetWidth × offsetHeight` — `updateSpec()` 이 `syncControls()` 안에서도 불리고, `ResizeObserver(cbStage)` 가 60ms 디바운스로 갱신한다.

## 다음 확장 아이디어
- **비동기 옵션 로딩** — `role="combobox"` 유지한 채 “Loading…” 행과 디바운스 검색(react-query 스타일) 시뮬레이션
- **그룹 접기/펼치기** — `.cb-gh` 를 버튼으로 만들어 `aria-expanded` 와 그룹 단위 선택(전체 선택) 추가
- **최근 선택(Recents) 섹션** — 검색어가 비었을 때 최근 선택 id 를 앞에 배치하는 5번째 레이아웃(`data-layout="recents"`)
- **가상화 목록** — 옵션이 200개 이상일 때 보이는 행만 렌더(고정 행 높이 + `scrollTop`)
- **조합형(Combi) 입력** — IME 조합 중 미리보기, `compositionend` 후 필터 적용
- **다국어 UI 토글** — 지금은 Korean Local 시나리오만 한국어. 시나리오와 무관한 `lang` 토글 추가
- **프리셋 JSON 가져오기/내보내기**, 시나리오별 옵션 편집 UI(옵션 목록을 textarea로 편집해 `SCENARIOS` 확장)
- **Tailwind export 동등화** — CSS export 와 같은 `data-active`·그룹 레일·Vercel 반전 등 룩별 변형까지 유틸리티로 반영
