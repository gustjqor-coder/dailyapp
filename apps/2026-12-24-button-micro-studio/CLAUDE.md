# CLAUDE.md — Button & Micro-Interaction Studio

Claude Code로 이어서 확장할 때의 구조 안내입니다. 빌드 도구는 없고 `index.html` 한 파일입니다(외부 요청 0, `file://` 동작).

## 파일 구조

```
index.html
├── <style>        디자인 토큰(:root / [data-theme="dark"]) · 3열 셸 · 좌측 레일(Scenario·Look·Micro-interaction·Size & Radius·Accent·Playback) · 중앙 Stage(상단바·.stage#bmStage > .bm-scroll > .bm-hero(.bm-card > .bm-ctx + #bmActions + #bmNote) + .bm-matrix(#mxGrid) · 피드 바) · 우측 레일(Content·Icons·Export·My Presets) · .snack · 반응형(1180 / 760 / 560 / 480)
├── <body>         상단바 / 좌: Scenario(6) · Look(6) · Micro-interaction(4) · Size(SM|MD|LG) + Radius slider 0–999 + quick chips · Accent(swatches 9 + #fAccent + #accentColor) · Playback(2 toggles) / 중앙: Stage(#heroEyebrow·#heroTitle·#heroDesc·#heroExtra·#bmActions·#bmNote·#mxGrid)·#feedBar / 우: Content(#fLabel·#fNote·#btnResetCopy) · Icons(#leadGrid·#trailGrid) · Export(3탭·#codeBox·복사·다운로드) · My Presets
└── <script>       한 개의 실행 블록 (아래 섹션 번호대로 이어짐)
    ├─ 1     Basics — $, $$, clamp, esc, fmtTime, snack, copyText, downloadFile, isHex/normHex, hexRgb/hexA/mixHex, lumOf/contrastInk, sq
    ├─ 2     Data — ICON_PATHS(선 아이콘 19) · BRAND_SVGS(google·apple) · svgIcon() · ICON_IDS/ICON_LABEL · SWATCHES(9) · SIZES(sm/md/lg) · MOTIONS(4) · LOOKS(6) · SCENARIOS(6) · SCEN_ORDER · TOGGLES(2) · MX_STATES(6) · CODE_NAME · DL_NAME
    ├─ 3     Engine — tokensFor(S) · variantTokens(S,T) · composeSh · shadowSet(S,T,base,isPrimary,vname) · transformStates(S,T) · motionHints(S,T) · VAR_DEFS · buildButtonCSS(S, live) — 단일 출처 CSS 생성기
    ├─ 4     Export — exportCSS · safeTpl · jsxIcon · exportReact(s) · exportTailwind(s) · codeOf(kind)
    ├─ 5     상태·정규화 — KEY_STATE/KEY_PRESETS/KEY_THEME, labelOf, cleanIcon, cleanState, loadPresets, savePresets, 전역 S/uiCode/MY_PRESETS
    ├─ 6     DOM refs + 런타임 변수(liveState, envOpen, tLoad, tOk, seqToken, lastLiveCss, saveTimer)
    ├─ 7     UI 빌더 — lookPreview(i) · buildScenarioTiles · buildLookGrid · buildMotGrid · buildToggles · buildSwatches · buildIconGrids
    ├─ 8     스테이지 렌더 — flashFeed · btnText · extraHtml(key) · envMenuHtml · renderHero · mxButtonHtml(state) · renderMatrix
    ├─ 9     컨트롤 동기화 — applyLiveCSS · applyStageTheme · syncControls · refreshCode · afterChange
    ├─ 10    Actions — saveNow/saveSoon · setTheme/toggleTheme · clearSeq/runSequence/replayLoading · applyScenario · applyLook · setMotion · setSize · setRadius · setAccent · setToggle · restoreCopy · renderPresets/savePreset/applySavedPreset/deleteSavedPreset · copyCode/downloadCode
    ├─ 11    wire() — 레일·내보내기·프리셋 이벤트 · 라이브 스테이지 mouseover/pointerdown/click · 바깥 클릭 시 메뉴 닫기 · 전역 단축키
    └─ 12    init() · window.__bm 테스트 훅
```

## 파이프라인 (단일 출처)

```
S (state)
  scenario('cta'|'checkout'|'split'|'save'|'danger'|'social') · look(0–5) · motion('tactile'|'sheen'|'lift'|'crisp')
  size('sm'|'md'|'lg') · radius(0–999, 999=pill) · accent(#rrggbb)
  leading/trailing(ICON_IDS, ''=none) · label(≤28) · note(≤90) · env('Preview'|'Staging'|'Production')
  playSeq(bool) · reduce(bool)

  ├─ tokensFor(S)   L=LOOKS[S.look] → canvas/surface/surface2/ink/ink2/muted/line/lineStrong/success/font/weight/tracking
  │                 Soft Tint만 accent로 캔버스·라인을 mix/hexA로 계산 · canvasGrad(accent 글로우 + 도트 그리드) · brutal/paper는 'none'
  ├─ variantTokens(S,T)  primary/ghost/danger/google/apple 각각 { bg, fg, bd, bgH, bgA, bdH, sheen, sh }
  │                 solid 룩: bg=accent, fg=contrastInk(accent), hover/active=mixHex(…,.90/.82) · soft: hexA(accent,.14) 배경 + 진한 accent 잉크
  │                 brutal: 2px #111 보더 + 하드 섀도(크기는 SIZES에서 파생한 h) · paper: 세리프·무그림자·잉크 보더
  │                 crisp 모션일 때 ghost/google의 hover 보더 = accent
  ├─ shadowSet(S,T,base,isPrimary,vname)  → { base, hov, act, focus }  (모션 4종 · brutal은 px 오프셋 하드 섀도)
  ├─ transformStates(S,T)  → { h, a }  (--bm-tr-h / --bm-tr-a)
  ├─ buildButtonCSS(S, live=true)   → <style id="liveButtonCss"> (#bmStage 스코프 · #bmStage[data-reduced="1"] 시뮬레이션 규칙 포함)
  ├─ buildButtonCSS(S, live=false)  → CSS 탭 + React export 안의 BUTTON_CSS (헤더 주석 포함, 정확히 같은 문자열)
  ├─ exportTailwind(S)              → tailwind.config 확장(colors p/g/d/go/ap, boxShadow, borderRadius.bm, keyframes/animation) + Button.tsx
  └─ exportReact(S)                 → BUTTON_CSS + Button + BUTTON_CONFIG + SequenceDemo(useState 타이머 1100/1500ms)

스테이지 DOM
  #bmStage[data-look][data-reduced](인라인 --canvas/--surface/--ink/--line/--accent/--canvas-grad/--canvas-size)
    └ .bm-scroll > .bm-hero > .bm-card(> .bm-ctx(#heroEyebrow·#heroTitle·#heroDesc·#heroExtra) · #bmActions(> .bm-spot > button.bm-btn(#livePrimary)[.is-loading|.is-success] [+ .bm-split(#liveSeg) + #envMenu] | #liveSecondary))
                              > .bm-note#bmNote
                  > .bm-matrix > #mxGrid > .mx-tile[data-state] > .mx-body > button.bm-btn[data-demo=state](+[disabled])
```

- **스테이지와 내보내기가 같은 CSS를 씁니다.** `afterChange() → applyLiveCSS()`가 `buildButtonCSS(S, true)` 결과가 `lastLiveCss`와 다를 때만 `<style id="liveButtonCss">`를 갈아끼웁니다. 모든 셀렉터 앞에 `#bmStage `가 붙고(미디어쿼리 내부 포함), 토큰 블록은 `:root` → `#bmStage`로 바뀝니다. live 모드에는 `#bmStage[data-reduced="1"] .bm-btn…` 규칙이 추가로 붙습니다.
- **변형은 "토큰 재정의"입니다.** `.bm-btn`이 `--bg/--fg/--bd/--bd-h/--bg-h/--bg-a/--sh/--sh-h/--sh-a/--sh-f/--sheen`을 `--bm-p-*`로 초기화하고, `.bm-btn--ghost|danger|google|apple`은 같은 로컬 변수를 `--bm-g/d/go/ap-*`로 다시 묶습니다. 상태 규칙(`:hover`, `:active`, `:focus-visible`, `[data-demo="…"]`)은 한 벌만 존재하고 로컬 변수만 읽습니다. 새 변형을 추가하려면 `VAR_DEFS`에 `[단축키, 변형명]`을 넣고 `variantTokens`에 값을 추가한 뒤 `.bm-btn--{변형명}` 토큰 매핑 줄을 추가하세요.
- **상태 스냅샷(`[data-demo]`)** — 매트릭스 타일은 `data-demo="hover|active|focus|loading|disabled"`로 같은 hover/active/focus 규칙을 강제 적용하고 `pointer-events:none`입니다. Hover/Active 타일의 변형은 라이브 hover/active와 **같은 토큰**(`--bm-tr-h/a`, `--sh-h/a`)에서 나오므로 항상 일치합니다(검증 스크립트가 getComputedStyle로 비교).
- **모션별 조건부 출력** — `sheen`은 `::before` + `@keyframes bm-sheen`(0.72s) + Hover 타일에선 `translateX(165%)` 고정 밴드, `crisp`는 `::after` 밑줄(`scaleX(0→1)`). 다른 모션에서는 이 규칙이 CSS에 아예 없습니다. Tailwind export도 같은 조건으로 `before:`/`after:` 유틸리티를 붙입니다.
- **brutal 하드 섀도** — 룩이 `brutal`이면 기본 섀도가 `${h}px ${h}px 0 #111`(h = SM 3 / MD 4 / LG 5)이고, hover는 `h+1`, active는 `h-2`(최소 1px)로 줄며 `transform`이 `translate(-1px,-1px)` / `translate(2px,2px)`로 움직입니다. 그림자 색은 캔버스 톤과 무관하게 `#111111` 고정(`shadowSet`의 `ink`).
- **focus 링** — `composeSh(base, '0 0 0 2px surface, 0 0 0 4px accent')`. 안쪽 2px는 버튼이 놓인 면(카드/타일 배경 = `T.surface`)과 같은 색으로 틈을 만들고 바깥 4px가 강조색입니다. 하드 섀도를 가진 룩도 유지됩니다.
- **시퀀스 상태** — `liveState`(`idle|loading|success`)는 전역 변수, `runSequence(force)`가 `seqToken`을 올리고 1100ms 후 success, 1500ms 후 idle로 `renderHero()`를 다시 호출합니다. `clearSeq()`는 토큰을 올려 예약된 타이머를 무효화하며 `afterChange()`가 항상 부릅니다. 시퀀스 중에는 `#bmActions`의 mouseover/pointerdown 피드가 무시됩니다. `playSeq`가 꺼져 있으면 클릭은 피드(`Click · label · sequence off`)만 남기고, `Replay loading`/`R`은 항상 `runSequence(true)`입니다.
- **문구(labels)** — `labelOf(S)`가 빈 라벨일 때 시나리오 기본 라벨을 돌려줍니다. `applyScenario(key)`는 시나리오의 label/note/leading/trailing/env를 S에 복사하므로 시나리오를 바꾸면 이전 편집이 초기화됩니다(룩·모션·크기·반경·강조색은 유지).
- **분할 버튼** — 시나리오 `split`에서만 `.bm-split`(메인 버튼 + `.bm-btn--seg`)을 렌더합니다. 세그먼트는 `border-left: var(--bm-seg-div)`이고 메인 버튼은 `border-right-width:0`입니다(brutal은 `2px solid #111`, 일반 룩은 반투명 잉크/화이트, soft는 accent 34%). 메뉴(`#envMenu .bm-mi[data-env]`)는 `envOpen`일 때만 DOM에 있습니다.
- **매트릭스 버튼** — 시나리오의 주 버튼 변형(`SC.pv`: primary/danger/google) + 현재 편집 중인 라벨·아이콘을 그대로 씁니다. Loading 칸은 `SC.loading` 문구 + `.bm-spinner`입니다. split 시나리오의 매트릭스는 분할이 아닌 메인 버튼만 보여줍니다.
- **라벨/메타 문구는 모두 ASCII 위주** — Mono 폰트(JetBrains Mono)는 라틴 서브셋이라 한글은 시스템 폰트로 대체됩니다.

## 주요 함수 / 상수

| 함수 / 상수 | 역할 |
| --- | --- |
| `LOOKS` (6) | `{ key, name, style('solid'\|'soft'\|'brutal'\|'paper'), dark, accent, canvas, surface, surface2, ink, ink2, muted, line, lineStrong, success, btnBorder, btnBorderHover, sh, ghostSh, ghostBg/Ink/Border/HoverBg/HoverBorder/ActiveBg, danger, weight, tracking, font }`. 새 룩은 이 객체 하나만 추가하면 미리보기·라이브 CSS·3종 내보내기가 자동 반영(단, `variantTokens`의 `style` 분기와 `tokensFor`의 soft 처리 확인) |
| `SIZES` (3) | sm/md/lg — `{ label, h, px, fs, gap, ic, seg, ul }` → CSS 변수 `--bm-h/px/fs/gap/ic/seg-px/ul` |
| `MOTIONS` (4) | tactile/sheen/lift/crisp — `{ name, hint }`(카드 캡션용). 실제 동작은 `shadowSet`·`transformStates`·`buildButtonCSS`의 모션 분기 |
| `SCENARIOS` (6) | `name, short, icon, eyebrow, title, desc, pv(주 버튼 변형), split?, envs?, env, secondary{variant,label,leading,trailing}, label, leading, trailing, note, loading, success` |
| `tokensFor(S)` | 룩 + 강조색에서 캔버스·표면·잉크·라인 토큰과 `canvasGrad` 계산(스테이지 테마·CSS 공용) |
| `variantTokens(S, T)` | 5개 변형의 색/셰인/기본 섀도. crisp 모션의 ghost/google hover 보더, brutal 하드 섀도가 여기서 정해짐 |
| `shadowSet(S, T, base, isPrimary, vname)` | 모션별 hover/active/focus box-shadow 목록을 합성(`composeSh`) |
| `buildButtonCSS(S, live)` | 단일 출처 CSS 생성기. 토큰 → `.bm-btn` → 변형 매핑 → (모션 조건부) 셰인/밑줄 → 상태·demo·disabled·success → spinner/split → reduced-motion 미디어쿼리(+live면 data-reduced 규칙). React 템플릿 리터럴에 들어가므로 백틱·`${`·`</script>` 금지 |
| `exportReact(S)` | `BUTTON_CSS`(CSS 탭과 동일, `safeTpl`로 백틱/`${` 방어) + `Button` + `BUTTON_CONFIG` + `SequenceDemo`. 아이콘은 `jsxIcon()`으로 JSX 변환, 문자열은 `sq()`로 이스케이프 |
| `exportTailwind(S)` | `tailwind.config.js` 확장 블록 + `Button.tsx`(BASE + VARIANTS + 모션 before/after/translate 유틸리티 + `animate-bm-spin`) |
| `cleanState(raw)` | localStorage·프리셋·`setState`의 관문. look 0–5, motion/size 화이트리스트, radius 0–999 클램프, accent `#rrggbb` 아니면 룩 기본값, leading/trailing은 `''` 또는 `ICON_PATHS`/`BRAND_SVGS` 키만 허용, label ≤28·note ≤90, env는 시나리오 envs 안에서만, playSeq 기본 true·reduce 기본 false |
| `afterChange()` | `clearSeq → applyLiveCSS → applyStageTheme → renderHero → renderMatrix → refreshCode → syncControls → saveSoon` |
| `applyStageTheme()` | `#bmStage`의 인라인 CSS 변수(`--canvas` … `--canvas-grad`, `--canvas-size`)와 `data-look`/`data-reduced` 갱신 |
| `renderHero()` / `renderMatrix()` | `#bmActions` innerHTML 재구성(라이브 상태 포함) / 6개 `.mx-tile` 재구성 |
| `runSequence(force)` / `replayLoading()` | 1100ms Loading → 1500ms Success 시퀀스. `replayLoading()`은 강제 실행 |
| `applyScenario` / `applyLook` | 시나리오 전환(문구·아이콘·env 복사) / 룩 전환(강조색을 룩 기본값으로) |
| `window.__bm` | 테스트 훅 — `state`, `setState(patch)`, `tokens()`, `variants()`, `applyScenario`, `applyLook`, `setMotion/setSize/setRadius/setAccent/setToggle`, `runSequence/replayLoading/clearSeq`, `liveState()`, `isEnvOpen()`, `toggleTab/codeKind/code/css/liveCss/liveCssText`, `savePreset/applySavedPreset/deleteSavedPreset/presets`, `feed()`, `flashFeed`, `cleanState/defaultState`, `saveNow` |

## 확장할 때 체크리스트

1. **상태를 추가하면** `cleanState` · `syncControls` · `afterChange` · `buildButtonCSS`(또는 토큰) · export 2종 · 프리셋 훅까지 한 번에 연결하세요.
2. **CSS 문자열을 바꾸면** `{`/`(` 균형, 백틱/`${` 부재, `var(--bm-*)` 참조가 모두 `:root`/`#bmStage`에 정의됐는지 확인하고, React 탭에서 `BUTTON_CSS === CSS 탭`을 재확인하세요.
3. **레이아웃** — 1600×1028에서 `#railLeft`·`#railRight`·`#bmScroll`의 `scrollHeight === clientHeight`, 31개 폭(1600→360)에서 `document.documentElement.scrollWidth <= innerWidth`를 확인하세요.
4. **스크린샷** — 대표 상태는 UI 클릭으로 만든 뒤(예: `.scn[data-checkout]`, `.mot[data-k="lift"]`) 1600×1028 DPR 2로 캡처합니다. `page.screenshot(full_page=True)`는 쓰지 마세요.
