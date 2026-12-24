# CLAUDE.md — Form Input & Validation Studio

Claude Code로 이어서 확장할 때의 구조 안내입니다. 빌드 도구는 없고 `index.html` 한 파일입니다(외부 요청 0, `file://` 동작).

## 파일 구조

```
index.html
├── <style>        디자인 토큰(:root / [data-theme="dark"]) · 3열 셸 · 좌측 레일(Scenario·Look·Label & Motion·Size·Radius·Border·Accent) · 중앙 Stage(상단바·.stage#fiStage > .fi-scroll > .fi-preview(.fi-card > .fi-ctx + #liveForm + #liveNote) + .fi-matrix(#mxGrid) · 피드 바) · 우측 레일(Content·Field Details·Export·My Presets) · .snack · 반응형(1180 / 760 / 560 / 480)
├── <body>         상단바 / 좌: Scenario(6) · Look(6) · Label(3: Top|Floating|Inset) + Error Motion(2: Shake|Expand) + reduced-motion 토글 · Size(SM|MD|LG) + Radius slider 0–999 + chips · Border slider 1–3 + chips · Accent(swatches 9 + #fAccent + #accentColor) / 중앙: #heroEyebrow·#heroTitle·#heroDesc·#heroExtra·#liveForm·#liveNote·#mxGrid·#feedBar / 우: Content(#fLabel·#fPlaceholder·#fHelper·#fError·#btnResetCopy) · Field Details(#togGrid 6) · Export(3탭·#codeBox·복사·다운로드) · My Presets
└── <script>       한 개의 실행 블록 (아래 섹션 번호대로 이어짐)
    ├─ 1     Basics — $, $$, clamp, esc, pad2, fmtTime, snack, copyText, downloadFile, isHex/normHex, hexRgb/hexA/mixHex, lumOf/contrastInk, sq
    ├─ 2     Data — ICON_PATHS(18) · svgIcon() · SWATCHES(9) · INTER_FI/MONO_FI/SERIF_FI · SIZES(sm/md/lg) · LABELS(3)/LABEL_ORDER · MOTIONS(shake/expand)/MOTION_ORDER · LOOKS(6) · SCENARIOS(6) · SCEN_ORDER · TOGGLES(6) · MX_STATES(6) · CODE_NAME/DL_NAME/STR_LABEL
    ├─ 3     Validation engine — digitsOf · luhn · formatValue(mode, raw, max) · validateValue(mode, value) · strengthOf(v) · inviteCount(v)  (React export에 같은 로직이 그대로 실림)
    ├─ 4     Engine — tokensFor(S) · ringFor(T, c) · buildInputCSS(S, live) — 단일 출처 CSS 생성기
    ├─ 5     Export — safeTpl · exportTailwind(S) · exportReact(S) · codeOf(kind)
    ├─ 6     상태·정규화 — KEY_STATE/KEY_PRESETS/KEY_THEME, cleanCopy, cleanState, loadPresets, savePresets, 전역 S/uiCode/MY_PRESETS/liveVals/liveTouched/liveShown/liveFocus/dirty
    ├─ 7     DOM refs
    ├─ 8     UI 빌더 — buildScenarioTiles · lookPreview(i) · buildLookGrid · buildMotGrid · buildToggles · buildSwatches
    ├─ 9     스테이지 렌더·검증 — getField · effCopyFor(f) · fieldState · fieldMarkup(o) · liveFieldHtml · extraHtml(sc, vals) · updateExtra · flashFeed · renderHero · syncLiveFieldEl · patchLiveField · replayErrAnim · renderMatrix · feedForState · submitLive · fillValid · resetLive · replayError
    ├─ 10    컨트롤 동기화 — applyLiveCSS · applyStageTheme · syncControls · refreshCode · afterChange
    ├─ 11    Actions — saveNow/saveSoon(dirty 플래그) · setTheme/toggleTheme · applyScenario/applyLook/setLabelStyle/setErrorMotion/setSize/setRadius/setBorder/setAccent/setToggle/restoreCopy/setCopy · renderPresets/savePreset/applySavedPreset/deleteSavedPreset · copyCode/downloadCode
    ├─ 12    wire() — 레일·내보내기·프리셋 이벤트 · 라이브 폼(input/focusin/focusout/click reveal/submit) · 매트릭스 타일 클릭 · pagehide flush · 전역 단축키
    └─ 13    init() · window.__fi 테스트 훅
```

## 파이프라인 (단일 출처)

```
S (state)
  scenario('signin'|'checkout'|'profile'|'invite'|'otp'|'korean') · look(0–5) · labelStyle('top'|'float'|'inset')
  errorMotion('shake'|'expand') · size('sm'|'md'|'lg') · radius(0–999, 999=pill) · border(1–3) · accent(#rrggbb)
  helper/counter/reveal/strength/required/leading(bool) · reduce(bool) · copy{label≤28, placeholder≤48, helper≤70, error≤70}

  ├─ tokensFor(S)   L=LOOKS[S.look] → canvas/surface/surface2/ink/ink2/muted/ph/line/lineHover/inputBg/disabledBg/good/bad/sh/btn*/font/weight
  │                 Soft Tint만 accent로 canvas·surface2·line·ink를 mixHex/hexA로 계산 · brutal/paper 외에는 canvasGrad(accent 글로우 + 도트 그리드)
  ├─ ringFor(T, c)  상태별 box-shadow = (T.sh가 none이 아니면 T.sh + ', ') + '0 0 0 3px ' + hexA(c, alpha)  → brutal은 하드 섀도 유지
  ├─ buildInputCSS(S, live=true)   → <style id="liveInputCss"> (#fiStage 스코프 · #fiStage[data-reduced="1"] 시뮬레이션 규칙 포함)
  ├─ buildInputCSS(S, live=false)  → CSS 탭 + React export 안의 INPUT_CSS (헤더 주석만 다르고 규칙은 완전히 동일)
  ├─ exportTailwind(S)             → tailwind.config 확장(colors fi-*, borderRadius/borderWidth.fi, boxShadow fi-*, keyframes/animation) + FormField.tsx(유틸리티)
  └─ exportReact(S)                → INPUT_CSS + FORM + FIELDS + formatValue/validateValue/strengthOf + Glyph + FormField + ValidationForm
```

- **스테이지와 내보내기가 같은 CSS를 씁니다.** `afterChange() → applyLiveCSS()`가 `buildInputCSS(S, true)` 결과가 `lastLiveCss`와 다를 때만 `<style id="liveInputCss">`를 갈아끼웁니다. 모든 셀렉터(쉼표로 나열된 선택자 하나하나까지)에 `#fiStage `가 붙고, 토큰 블록은 `:root` → `#fiStage`로 바뀝니다. live 모드에는 `#fiStage[data-reduced="1"] …` 규칙이 추가로 붙습니다. 검증 스크립트는 live CSS에서 헤더 주석·`#fiStage[data-reduced="1"]` 줄을 제거하고 `#fiStage ` 접두사와 `:root{`를 되돌린 문자열이 CSS 탭과 같은지 확인합니다.
- **상태는 `data-state` 하나로 구동됩니다.** 라이브 폼과 매트릭스 타일 모두 `.fi-field[data-state="default|focus|filled|valid|error|disabled"]`를 쓰고, CSS는 이 속성만 읽습니다. 라이브의 포커스 링은 `.fi-control:focus-within`(filled 상태에서도 accent 보더)이 담당하고, valid/error 규칙이 뒤에 와서 우선합니다.
- **라이브 상태 계산** — `fieldState(f, v, focused, touched)`: 빈 값 + 포커스 → `focus`, 빈 값 → `default`, `validateValue` 통과 → `valid`, 포커스 중 미통과 → `filled`, 블러/제출 후 미통과 → `error`. `touch`는 블러·제출 시 켜지고 시나리오 전환·Reset 시 꺼집니다.
- **부분 갱신** — 입력 중에는 DOM을 다시 그리지 않고 `patchLiveField(id)`가 `data-state`·`aria-invalid`·`.fi-msg` 텍스트·`.fi-count`·`.fi-strength`만 갱신합니다(포커스·캐럿 유지). 룩·사이즈·토글·문구를 바꾸면 `afterChange() → renderHero()`가 폼을 다시 그리고 `liveVals`를 유지한 채 상태를 다시 계산합니다.
- **값 포맷** — `formatValue(mode, raw, max)`가 모드별로 입력을 다듬습니다: card(4-4-4-4, 16자리), expiry(`MM / YY`), cvc/otp(숫자), phone(`010-1234-5678`), amount(콤마 + 최대 9자리), handle(소문자·공백 제거·20자), 나머지 max 슬라이스. `input` 이벤트에서 포맷이 바뀌면 `input.value`에 되돌려 씁니다.
- **에러 모션** — `replayErrAnim(el)`이 `.is-err-anim`을 붙이고 700ms 뒤 제거합니다(연속 재생 시 reflow 후 재부착). CSS는 `errorMotion`에 따라 `.fi-field.is-err-anim[data-state="error"] .fi-control`(fi-shake) 또는 `… .fi-msg`(fi-expand) 중 하나만 생성합니다. `reduced`를 켜면 스테이지가 `data-reduced="1"`이 되고 live CSS의 `#fiStage[data-reduced="1"] …{animation:none !important; transition:none !important}`가 적용됩니다(내보내는 CSS에는 `@media (prefers-reduced-motion: reduce)`로).
- **라벨 스타일** — 같은 DOM(`label.fi-label` → `.fi-control > .fi-input`)을 CSS만 바꿔 세 가지로 그립니다. float은 라벨을 `position:absolute; top:calc(var(--fi-h)/2)`에 두고 `:has(.fi-input:focus)` / `:has(.fi-input:not(:placeholder-shown))`로 `top:0`으로 띄우며, 이때 인풋 placeholder는 `' '`로 비워 둡니다. inset은 컨트롤의 `padding-top/bottom`을 `--fi-inset-pt/pb`로 밀어 라벨을 위에 얹습니다. leading icon이 있으면 `data-lead="1"`로 float 라벨의 left를 아이콘 폭만큼 민 위치로 보정합니다.
- **매트릭스** — 대표 필드는 `SC.primary`(signin=email, checkout=card, profile=handle, invite=emails, otp=code, korean=amount). 각 타일은 `state`별 값(`demoFilled`/`demoValid`/`demoError`)을 `formatValue`로 포맷해 넣고, 입력은 `readonly tabindex="-1" data-demo="state"`(disabled 타일은 `disabled`)입니다. 매트릭스 업데이트는 `renderMatrix()` 한 곳에서 HTML 문자열(`fieldMarkup`)로 만듭니다.
- **extra 블록** — `extraHtml(sc, vals)`가 시나리오별 컨텍스트(인보이스·`@handle` 링크·`n / 5 invited`·OTP 도트·`₩` 금액 박스)를 그리고, 입력 중에는 `updateExtra()`가 `#heroExtra`만 갱신합니다.
- **문구 덮어쓰기** — `effCopyFor(f)`가 대표 필드에 한해 `S.copy`의 비어 있지 않은 값을 기본값보다 우선합니다. `fLabel/fPlaceholder/fHelper/fError` 입력 → `setCopy(key, val)` → `afterChange()`. 시나리오를 바꾸면 `S.copy`는 초기화됩니다.
- **저장** — `saveSoon()`은 `dirty=true` 후 120ms 디바운스로 `saveNow()`; `pagehide`에서는 `dirty`일 때만 flush합니다(로드 직후 등 저장할 변경이 없으면 건드리지 않음). `cleanState()`가 모든 필드를 범위/화이트리스트로 클램프합니다.
- **한 글자 함정** — `buildInputCSS`의 `@media (prefers-reduced-motion)` 규칙처럼 선택자를 쉼표로 나열할 때는 반드시 `pfx([...])` 헬퍼로 **각 선택자마다** 스코프 접두사를 붙이세요. 첫 선택자에만 붙이면 live CSS에서 뒤쪽 선택자가 전역으로 새어 나가 `animation:none !important`가 스테이지 밖까지 적용됩니다.

## 주요 함수 / 상수

| 함수 / 상수 | 역할 |
| --- | --- |
| `LOOKS` (6) | `{ key, name, accent, dark, minBorder, canvas, surface, surface2, ink, ink2, muted, ph, line, lineHover, inputBg, disabledBg, good, bad, sh, btnBg, btnFg, btnBd, btnSh, font, weight, labelWeight, btnWeight, tracking }`. 새 룩은 이 객체 하나만 추가하면 미리보기·라이브 CSS·3종 내보내기에 자동 반영 |
| `SCENARIOS` (6) | `{ key, name, tile, icon, eyebrow, title, desc, submit, note, primary, fields[] }`. 필드: `{ id, label, placeholder, helper, error, max, mode, icon?, suffix?, optional?, demoFilled?, demoValid, demoError? }` |
| `SIZES` (3) | sm/md/lg — `{ h, fs, px, label, insetPt, insetPb, ic, gap }` → `--fi-h/fs/px/lfs/inset-pt/inset-pb/ic/gap` |
| `LABELS` (3) / `MOTIONS` (2) | 라벨 스타일(`top`/`float`/`inset`)과 에러 모션(`shake`/`expand`)의 표시 이름·힌트. 동작은 `buildInputCSS`의 분기 |
| `TOGGLES` (6) | helper / counter / reveal / strength / required / leading — DOM 렌더 시 포함 여부를 결정 |
| `formatValue(mode, raw, max)` | 입력값 자동 포맷(card/expiry/cvc/otp/phone/amount/handle/기본) |
| `validateValue(mode, value)` | 모드별 유효성 검사(email/password/card-Luhn/expiry-future/cvc/handle/bio/invite/otp/phone-KR/amount-KR/name-KR/plain) |
| `strengthOf(v)` | 비밀번호 강도 0–4 → `STR_LABEL` 색인, `data-score` |
| `tokensFor(S)` | 룩 + 강조색에서 캔버스·표면·잉크·라인 토큰과 `canvasGrad` 계산(스테이지·CSS·Tailwind 공용) |
| `buildInputCSS(S, live)` | 단일 출처 CSS 생성기. 토큰 → 구조 → 라벨 스타일 → 상태 → 에러 모션 → 제출 버튼 → reduced-motion 미디어쿼리(+live면 data-reduced 규칙). React 템플릿 리터럴에 들어가므로 백틱·`${`·`</script>` 금지 |
| `exportReact(S)` | `INPUT_CSS`(CSS 탭과 동일, `safeTpl`로 백틱/`${` 방어) + `FORM`/`FIELDS` + 검증 함수 + `Glyph` + `FormField` + `ValidationForm` |
| `exportTailwind(S)` | `tailwind.config.js` 확장 블록 + 유틸리티 `FormField.tsx`(상태·라벨 스타일·`group-has-[input:not(:placeholder-shown)]` 플로팅 라벨) |
| `fieldMarkup(o)` | 라이브/매트릭스 공용 필드 HTML. `o = { f, state, value, label, placeholder, helper, error, id, readOnly, demo, shown }` |
| `patchLiveField(id, {silent})` | 라이브 필드의 상태·메시지·카운터·강도만 제자리 갱신. error 전환 시(=`silent` 아님) `replayErrAnim` |
| `fieldState(f, v, focused, touched)` | 라이브 상태 계산 |
| `submitLive()` | 전체 검증 → 오류 시 오류 수 피드 + 첫 오류 필드 포커스 / 성공 시 성공 피드 |
| `fillValid() / resetLive() / replayError()` | 데모 값 채우기 / 초기화 / 대표 필드 오류 재생(라이브 + 매트릭스 Error 타일 애니메이션, `R`) |
| `window.__fi` | 테스트 훅: `state`, `setState(patch)`, `applyScenario/applyLook/setLabelStyle/setErrorMotion/setSize/setRadius/setBorder/setAccent/setToggle/setCopy/restoreCopy`, `fillValid/resetLive/replayError/submitLive`, `liveVals`, `code(kind)`, `css()`, `liveCss()`, `liveCssText()`, `presets()`, `feed()` 등 |

## 확장 아이디어

- **필드 타입 추가** — `formatValue`/`validateValue`에 모드(예: 날짜 `YYYY-MM-DD`, URL, 사업자등록번호)를 추가하고 `SCENARIOS`에 필드를 넣은 뒤, `fieldMarkup`의 `inputmode` 맵에 한 줄 추가하면 라이브·매트릭스·내보내기(React 검증 함수도 같은 스위치)까지 함께 늘어납니다.
- **새 룩** — `LOOKS`에 객체 하나 추가. `tokensFor`의 `soft` 같은 파생 분기를 원하면 `L.key` 조건을 추가하세요.
- **새 에러 모션** — `MOTIONS`에 항목을 추가하고 `buildInputCSS`의 에러 모션 분기에 `@keyframes` + `.is-err-anim` 규칙을 추가합니다(Tailwind의 keyframes/animation도 같은 조건으로).
- **매트릭스 전 필드 보기** — 지금은 대표 필드만 매트릭스에 표시합니다. `renderMatrix()`에서 `SC.fields`를 순회해 필드별 6칸 그리드를 쌓으면 멀티 필드 상태 비교가 됩니다.
- **접근성/검증 강화** — `aria-describedby`로 메시지 id 연결, 비밀번호 규칙(대문자·기호)별 메시지 분기, 비동기 중복 검사(핸들)의 로딩 상태(`aria-busy`) 추가.
- **프리셋 공유** — `S`를 URL 해시(base64)나 JSON 파일로 내보내기/불러오기. `cleanState()`가 그대로 검증기 역할을 합니다.
