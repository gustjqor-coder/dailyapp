# CLAUDE.md — Command Palette & Shortcut Studio

Claude Code로 이어서 확장할 때의 구조 안내입니다. 빌드 도구는 없고 `index.html` 한 파일입니다(외부 요청 0, `file://` 동작).

## 파일 구조

```
index.html
├── <style>        디자인 토큰(:root / [data-theme="dark"]) · 3열 셸 · 좌측 레일(Scenario·Look·Size & Shape·Toggles·Keycap·Motion) · 중앙 Stage(상단바·.stage 목업 #mockApp·#cmdkRoot 팔레트·피드백 바·이벤트 로그) · 우측 레일(Active Item·Export·My Presets) · .snack · 반응형(1180 / 760 / 420)
├── <body>         상단바 / 좌: Scenario(6) · Look(6) · Size & Shape(슬라이더 4 + Density) · Toggles(6) · Keycap(3) · Motion(3) / 중앙: Stage(캔버스 토글·#btnOpen·#stage·#cmdkRoot > .cmdk-dialog > head/crumb/list/peek/footer·#feedBar·.logbox) / 우: Active Item(fPlaceholder·fLabel·fKeys·btnAdd·btnDel) · Export(3탭·#codeBox·복사·다운로드) · My Presets
└── <script>       한 개의 실행 블록 (아래 섹션 번호대로 이어짐)
    ├─ 1     Basics — $, $$, clamp, esc, fmtTime, snack, copyText, downloadFile
    ├─ 2     ICONS(내부 SVG path) · svgIcon() · cmd()/sub() 헬퍼 · SCENARIOS 6 · SCEN_ORDER · LOOKS 6 · DENSITY 3 · MOTIONS 3 · KEYCAPS 3 · TOGGLES 6 · EFFECTS · CODE_NAME · cloneItems()
    ├─ 3     palette engine — fuzzy() · parseKeys() · gradCss() · buildPaletteCSS(s, live) — 단일 출처 CSS 생성기
    ├─ 4     exportTailwind(s) · exportReact(s) · codeOf(kind) · kfProps() · itemsForExport() · kbdTwClass() · twGradClass()
    ├─ 5     상태·정규화 — numOr, cleanKeys, cleanSub, cleanItems, defaultState, cleanState, loadPresets, savePresets, 전역 S/uiCode/MY_PRESETS/EVENTS/MOCK/P
    ├─ 6     DOM refs
    ├─ 7     팔레트 런타임 — currentRows · activeRow · highlightHtml · renderList · updateActiveDom · renderCrumb · renderPeek · syncChrome · syncActiveEditor · renderAll · moveSel · applyEffect · pushEvent · renderFeed · renderLog · runRow · leaveSubmenu · goBack · openPalette · closePalette · togglePalette · replayMotion
    ├─ 8     renderMock() — 시나리오 앱 목업(.mk-*) + MOCK.sidebar/layout + --mk-accent 인라인
    ├─ 9     UI 빌더·sync — buildScenarioTiles · lookPreview · buildLookGrid · buildToggles · setRangeFill · syncControls · applyLiveCSS · refreshCode · afterChange
    ├─ 10    Actions — saveNow/saveSoon · setTheme/toggleTheme · applyScenario · applyLook · setDensity/setKeycap/setMotion/setCanvas · setActiveLabel/setActiveKeys/setPlaceholder · addCommand/deleteCommand · renderPresets/savePreset/applySavedPreset/deleteSavedPreset · copyCode/downloadCode
    ├─ 11    wire() — 이벤트 위임 · 팔레트 입력/목록/오버레이 · 전역 단축키
    └─ 12    init() · window.__cps 테스트 훅
```

## 파이프라인 (단일 출처)

```
S (state)
  scenario · look · width · radius · blur · scrim · density · keycap · motion
  showShortcuts · showIcons · showGroups · showFooter · showDescriptions · showSubPreview
  placeholder · canvas · items[ { id, group, icon, label, desc, keys[], msg, eff, sub?[] } ]

  ├─ lookTokens  = LOOKS[S.look].T        (bg/fg/muted/border/accent/selBg/selFg/icoBg/icoFg/kbd*/shadow/font, Arc는 grad)
  ├─ density     = DENSITY[S.density]     (py/px/fs/descFs/gap/listPad/groupPad/headFs)
  ├─ motion      = MOTIONS[S.motion]      (durMs/ease/from/out)
  ├─ keycap      = KEYCAPS[S.keycap].css  (Raised 2px border-bottom · Flat · Outline)
  │
  ├─ buildPaletteCSS(S, live=true)   → <style id="livePaletteCss"> (셀렉터 #cmdkRoot 스코프, backdrop position:absolute)
  ├─ buildPaletteCSS(S, live=false)  → CSS 탭 + React export 안의 PALETTE_CSS (정확히 같은 문자열)
  ├─ exportTailwind(S)               → tailwind.config 확장 + 임의값 유틸리티 CommandPalette JSX
  └─ exportReact(S)                  → PALETTE_CSS + COMMANDS(JSON) + ICON_PATHS(쓰인 아이콘만) + fuzzy/getRows/Highlight + useCommandPalette + <CommandPalette />

스테이지 DOM  #cmdkRoot.cmdk-backdrop > .cmdk-dialog > .cmdk-head(.cmdk-input, .cmdk-esc) · .cmdk-crumb · .cmdk-list > .cmdk-group > .cmdk-group__label + .cmdk-item(> .cmdk-item__ico · __main(> __label(> mark) + __desc) · __keys(> .cmdk-kbd) · __sub) · .cmdk-peek · .cmdk-footer
```

- **스테이지와 내보내기가 같은 CSS를 씁니다.** `afterChange() → applyLiveCSS()`가 `buildPaletteCSS(S, true)` 결과가 `lastLiveCss`와 다를 때만 `<style id="livePaletteCss">`를 갈아끼웁니다. 모달이 열릴 때마다 `cmdk-in` 애니메이션이 새로 시작되고, `data-state="closing"`이면 `cmdk-fade-out`/`cmdk-out`으로 130–150ms 뒤 `hidden` 처리합니다.
- **`live` 모드 차이**: `:root` → `#cmdkRoot`, `.cmdk-backdrop` → `#cmdkRoot.cmdk-backdrop`(position:absolute, z-index:20), 나머지 셀렉터는 `#cmdkRoot ` 접두. `#cmdkRoot[hidden]{display:none !important}`와 `#cmdkRoot [hidden]` 규칙이 추가됩니다. CSS 탭/React `PALETTE_CSS`에는 헤더 주석(`/* Look: … */`)이 붙고 live에는 없습니다.
- **React `PALETTE_CSS`는 템플릿 리터럴**입니다. CSS 문자열에는 백틱·`${`가 들어가면 안 됩니다(주석 포함).
- **Arc Vivid만 그라데이션**: `LOOKS[4].T.grad.stops`에서 `--cmdk-grad: linear-gradient(135deg, #30145c 0%, …)`를 만들고 `.cmdk-dialog{background:var(--cmdk-grad, var(--cmdk-bg))}`. Tailwind는 같은 stops로 `bg-[linear-gradient(135deg,#30145c_0%,…)]` 클래스를 만듭니다(공백은 `_`).
- **키캡 스타일은 CSS에 구워집니다**: `KEYCAPS[keycap].css`가 `.cmdk-kbd{…}` 뒤에 그대로 붙으므로 스타일 전환 시 라이브 CSS와 3종 내보내기가 함께 바뀝니다.
- **모션**: `MOTIONS[motion]`의 `from`/`out` 선언 문자열이 `@keyframes cmdk-in{from{…}to{opacity:1;transform:none}}`·`@keyframes cmdk-out{to{…}}`에 들어가고, dialog에 `animation:cmdk-in var(--cmdk-enter-dur) var(--cmdk-enter-ease) both`. `@media (prefers-reduced-motion: reduce)`에서 backdrop/dialog 애니메이션과 item transition을 끕니다.
- **표시 토글 6종은 DOM 렌더링**에서 처리합니다(`renderList`·`renderPeek`·`syncChrome`): showShortcuts(키캡·ESC 숨김), showIcons, showGroups(그룹 라벨), showFooter(`#cmdkFooter` hidden), showDescriptions, showSubPreview(peek).

## 주요 함수 / 상수

| 함수 / 상수 | 역할 |
| --- | --- |
| `ICONS` / `svgIcon(name)` | 24×24 stroke 아이콘 내부 path 맵(약 45종). `cleanState`는 모르는 아이콘 이름을 `sparkles`로 바꿉니다 |
| `SCENARIOS` | 6개 시나리오. `accent`(목업 강조색) · `app`(목업 데이터: name/logo/team/domain/kicker/page/cta/nav/stats/rows) · `items`(명령 배열). 명령 필드: `id, group, icon, label, desc, keys[], msg, eff, sub?[]`; 자식: `label, desc, keys[], msg, eff` |
| `eff` (EFFECTS) | `theme-light` · `theme-dark` · `theme-system` · `toggle-sidebar` · `toggle-layout` — 실행 시 실제 앱 테마/목업을 바꿉니다 |
| `LOOKS` | 6종 룩. `{ name, T:{ bg, fg, muted, border, accent, selBg, selFg, icoBg, icoFg, kbdBg, kbdFg, kbdBorder, shadow, font, grad? } }`. 새 룩은 이 객체 하나만 추가하면 프리뷰 카드·라이브 CSS·3종 내보내기가 자동 반영 |
| `DENSITY` / `MOTIONS` / `KEYCAPS` | 밀도 3종 / 모션 3종 / 키캡 3종 토큰. CSS 변수 `--cmdk-item-py` 등·`--cmdk-enter-dur`·`.cmdk-kbd` 규칙으로 방출 |
| `fuzzy(q, text)` | 전방 일치 subsequence 점수 + `hits`(원문 인덱스). 단어 시작 보너스, 연속 일치 가점, 시작 부분 일치 보너스. 매칭 실패 시 `null` |
| `parseKeys(str)` | `"⇧⌘P"` → `['⇧','⌘','P']`, `"G I"` → `['G','I']`, `"GD"` → `['G','D']`, 최대 4토큰 |
| `buildPaletteCSS(s, live)` | 단일 출처 CSS 생성기. 토큰 → backdrop/dialog → head/input/crumb → list/group/item → kbd → empty/peek/footer → keyframes → reduced-motion |
| `exportReact(s)` / `exportTailwind(s)` / `codeOf(kind)` | 내보내기 3종. React의 `PALETTE_CSS`는 `buildPaletteCSS(s,false)` 결과를 그대로 보간 |
| `currentRows()` | 현재 `P.path`(서브메뉴)와 `P.query`로 행 목록 계산. 각 행 `{ key, item, child, ci, sub, label, desc, keys, group, icon, eff, msg, hits }`. 쿼리가 있으면 점수 내림차순 정렬 |
| `renderList()` / `renderPeek()` / `renderCrumb()` / `syncChrome()` / `syncActiveEditor()` | 팔레트 DOM·우측 Active Item 패널 동기화. `renderAll()`이 묶음 |
| `moveSel(delta)` | 선택 순환 이동 + `scrollIntoView({block:'nearest'})` + peek/Active Item 갱신 |
| `runRow(row, src)` | 서브메뉴 행이면 `P.path=[item.id]`로 드릴다운(쿼리 초기화·입력 포커스). 실행 행이면 `applyEffect` → `closePalette()` → `pushEvent(label, msg, src)` |
| `pushEvent` / `renderFeed` / `renderLog` | `EVENTS`(최신 3건, 메모리만)와 `#feedBar`(hot 상태)·`#logList` 갱신. 이벤트 `{ time, label, msg, src: '↵' \| 'click' }` |
| `openPalette(focusInput)` / `closePalette(instant)` / `togglePalette` | 열기(쿼리·path 초기화, `hidden=false`, `data-state="open"`), 닫기(닫힘 애니메이션 후 `hidden`), `⌘K Open/Close` 버튼 텍스트 동기화 |
| `replayMotion()` | `hidden` 토글로 팔레트 등장 애니메이션을 재시작(`R`) |
| `renderMock()` | `#mockApp` 내부를 시나리오 `app` 데이터로 렌더. `MOCK.sidebar`(off면 `.mk-side` 숨김), `MOCK.layout`('list' \| 'board' 3열 칸반), `--mk-accent`·`--mk-accent-soft` 인라인 설정 |
| `applyScenario(key, ensureOpen)` | 시나리오 전환: `S.items = cloneItems(SCENARIOS[key].items)`, `MOCK` 초기화, 피드바 문구 갱신, 팔레트 열림 유지/열기 |
| `addCommand()` / `deleteCommand()` | 활성 항목(또는 자식) 기준으로 같은 그룹에 `New command` 삽입 후 `#fLabel` 포커스·선택 / 삭제(최소 1개 명령 유지, 서브메뉴 자식은 그 자식만) |
| `setActiveLabel` / `setActiveKeys` / `setPlaceholder` | 편집 필드 → 활성 행 라벨/키/플레이스홀더 즉시 반영. `onActiveEdited()`가 리스트·peek·코드 갱신 |
| `cleanState(raw)` / `cleanItems` / `cleanSub` / `cleanKeys` | localStorage·프리셋·`setState`의 관문. 폭 460–720, 반경 6–24, blur 0–24, scrim 0–70, look 0–5, 아이콘/eff 화이트리스트, 항목 40개·자식 6개·키 4개 제한, 손상 타입은 기본값으로 |
| `window.__cps` | 테스트/콘솔 훅: `state, setState, applyScenario, applyLook, setDensity/setKeycap/setMotion/setCanvas/setTheme/toggleTheme, openPalette/closePalette/togglePalette/replayMotion, palette(), setQuery, moveSel, runActive, runKey, drill, goBack, leaveSubmenu, addCommand, deleteCommand, setActiveLabel, setActiveKeys, setPlaceholder, code(k), css(), liveCss(), liveCssText(), copyCode, downloadCode, toggleTab, codeKind, savePreset, applySavedPreset, deleteSavedPreset, presets(), events(), feed(), mock(), saveNow` |

## 상태 모델

- 키: `localStorage['cps.state.v1']`(120ms 디바운스 `saveSoon` + `pagehide` → `saveNow`), `cps.presets.v1`(`{ name, state }` 최대 12개), `cps.theme.v1`(`<head>` 인라인 스크립트가 첫 페인트 전에 `data-theme` 복원).
- `S.items`는 시나리오 전환 시 기본 목록으로 리셋되고, 라벨/키 편집·추가/삭제가 그대로 저장·내보내기에 반영됩니다. 프리셋 적용은 `cleanState`를 거쳐 `S` 전체를 교체합니다.
- `P = { open, query, path, sel, closing }`는 런타임 전용(저장 안 함). `P.path`는 서브메뉴 부모 id 배열(현재는 1단계)이고 `currentRows()`가 자식 행을 만듭니다.
- `EVENTS`, `MOCK`도 메모리 전용. 페이지 로드 시 `init()`이 `openPalette(false)`로 팔레트를 열어 둔 채 시작합니다(입력에 포커스를 주지 않아 `1–6`·`T`·`R` 단축키가 바로 동작).
- **테마와 캔버스 구분**: `data-theme`(스튜디오 셸, `cps.theme.v1`)과 `S.canvas`(스테이지 목업 라이트/다크, `.stage[data-canvas]`)는 별개입니다. 팔레트 룩은 둘과도 독립된 자기 토큰입니다.

## 주의

- **팔레트 입력에 포커스가 있으면 `1–6`·`T`·`R`·`C` 단축키는 발동하지 않습니다**(입력 문자로 취급). 전역 keydown은 `inField`일 때 이 단축키를 건너뛰고, `⌘K`/`Ctrl+K`·`Esc`만 예외입니다. 테스트에서 숫자 키를 누르기 전에는 `document.activeElement.blur()`를 하세요.
- **`⌘K` 열기/닫기**: `Meta+k`와 `Control+k` 모두 허용. 열 때는 입력에 포커스, 초기 로드/버튼/숫자 키로 열 때는 포커스를 주지 않습니다.
- **`Backspace` 2단계**: 입력값이 있으면 글자 삭제, 빈 값 + 서브메뉴면 부모로 복귀(부모 행 선택). `Esc`는 어디서든 닫기.
- **hover 동기화**: 목록 `mousemove`가 `P.sel`을 바꾸므로 Playwright에서 마우스를 움직이면 Active Item 패널과 peek가 따라 바뀝니다. 클릭 테스트는 `data-row` 또는 `data-key` 셀렉터를 쓰세요.
- **`Array.prototype.find` 등으로 얻은 행 객체는 매번 새 객체**이므로 편집은 반드시 `row.item` / `row.child`(S.items 내부 원본)를 수정해야 저장·내보내기에 반영됩니다.
- **React/Tailwind 내보내기의 COMMANDS**는 현재 `S.items`의 스냅샷입니다. 탭/복사를 누를 때마다 `codeOf(kind)`가 다시 생성되므로 상태 변경은 즉시 반영됩니다.
- **CSS 문자열 제약**: `buildPaletteCSS` 출력에는 백틱·`${`·`</script>`가 없어야 합니다(React 템플릿 리터럴·인라인 스크립트 안전).
- **아이콘 path**: `ICONS` 값은 `<svg>` 속성 없이 내부 태그만, dash-속성 대신 `stroke-width` 등 SVG 원문을 쓰고 래퍼 `svgIcon()`이 `fill="none" stroke="currentColor"`를 붙입니다. React에서는 `dangerouslySetInnerHTML`로 같은 path를 주입합니다.
- **스테이지 목업 강조색**: `renderMock()`이 `#mockApp`에 `--mk-accent`와 `color-mix(...)` 기반 `--mk-accent-soft`를 인라인 설정합니다. 시나리오 `accent`는 `SCENARIOS[key].accent`(app이 아님)입니다.
- **레이아웃**: 1600×1028 `.main`은 `300px / 1fr / 340px`, 좌우 레일 내부 스크롤 0(내용 높이 ≈ 950px, 한계 974px). 레일에 항목을 더 넣으면 `#railLeft`/`#railRight`의 `scrollHeight > clientHeight`를 확인하세요. ≤1180px에서 `.center`가 `order:-1; grid-column:1/-1`로 위로 가고 레일이 2열, ≤760px 1열. `.stage`는 container query 없이 `@media (max-width:760px)`로 목업 사이드바·스탯을 숨깁니다.
- **모바일 팔레트**: live CSS의 backdrop 패딩 `clamp(14px, 8%, 44px) 12px 16px`, dialog `width:var(--cmdk-width); max-width:100%; max-height:100%`라서 390px에서도 스테이지 안에 들어갑니다. 목록만 내부 스크롤.
- **Playwright**: 클립보드는 `context.grant_permissions(['clipboard-read','clipboard-write'])`, 다운로드는 `page.expect_download()`, reduced-motion은 `page.emulate_media(reduced_motion='reduce')`. 손상된 `localStorage` 테스트는 `Storage.prototype.setItem`을 잠시 막아 `pagehide`의 `saveNow`가 덮어쓰지 않게 하고 reload 후 새 realm에서 원래 메서드가 복원됩니다.

## 다음 확장 아이디어

- **다단계 서브메뉴**: `P.path`가 이미 배열이므로 `currentRows()`가 `path` 깊이만큼 내려가도록 바꾸고 자식에 `sub`를 허용하면 2–3단 드릴다운이 됩니다.
- **최근 사용(Recents) / 고정(Pin) 그룹**: `EVENTS`의 label을 `P` 상단 그룹으로 끌어올려 실행 빈도순·최근순 정렬.
- **시나리오 추가**: `SCENARIOS`에 `app` 목업 데이터와 `items` 배열을 넣고 `SCEN_ORDER`와 타일 아이콘만 추가하면 타일·숫자 키(`1–7`)·목업·내보내기가 자동으로 따라옵니다.
- **룩 추가**: `LOOKS`에 토큰 객체 하나만 추가(예: GitHub Dark, Material 3 Tonal, macOS Sequoia). `grad`를 주면 그라데이션 배경까지 3종 내보내기에 반영됩니다.
- **내보내기 확장**: Vue SFC / Svelte 컴포넌트, `<dialog>` + Popover API 버전, `aria-activedescendant` 접근성 변형, React 훅에 `onRun` 액션 핸들러 맵 생성.
- **팔레트 기능 확장**: 검색 하이라이트를 설명 문장에도, 최근 검색어 히스토리, 명령 별칭(keywords) 필드 추가, `⌘1–9`로 상위 결과 즉시 실행.
- **공유/저장**: 현재 상태와 편집한 명령을 URL 해시에 담아 퍼머링크로 공유, 내보낸 CSS를 `@layer`로 감싸는 옵션.
