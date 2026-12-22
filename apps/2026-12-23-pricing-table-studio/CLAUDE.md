# CLAUDE.md — Pricing Table & Toggle Studio

Claude Code로 이어서 확장할 때의 구조 안내입니다. 빌드 도구는 없고 `index.html` 한 파일입니다(외부 요청 0, `file://` 동작).

## 파일 구조

```
index.html
├── <style>        디자인 토큰(:root / [data-theme="dark"]) · 3열 셸 · 좌측 레일(Scenario·Look·Billing & Currency·Layout & Tiers·Shape & Accent·Display) · 중앙 Stage(상단바·.stage#ptStage > .pr-scroll > .pr-page 정적 헤더 + #prGridHost·#prMatrixHost·#prGuarantee·피드 바) · 우측 레일(Edit Tier·Export·My Presets) · .snack · 반응형(1180 / 760 / 420)
├── <body>         상단바 / 좌: Scenario(6) · Look(6) · Billing & Currency(Monthly|Annual · USD|KRW|EUR · discount 0–40) · Layout & Tiers(Standard|Featured · 2/3/4 tiers · #togMatrix) · Shape & Accent(radius 6–28 · density 3 · swatches 9 + #fAccent + #accentColor) · Display(4 toggles) / 중앙: Stage(#prEyebrow·#prTitle·#prSub·#prToggle(knob+2 buttons)·#prSave·#prGridHost·#prMatrixHost·#prGuarantee)·#feedBar / 우: Edit Tier(#tierTabs·#fName·#fBadge·#fPrice·#fCta·#fDesc·#togHighlight) · Export(3탭·#codeBox·복사·다운로드) · My Presets
└── <script>       한 개의 실행 블록 (아래 섹션 번호대로 이어짐)
    ├─ 1     Basics — $, $$, clamp, esc, fmtTime, snack, copyText, downloadFile, isHex/normHex, hexRgb/hexA/mixHex, lumOf/contrastInk, groupNum
    ├─ 2     ICONS(내부 SVG path) · svgIcon() · CHECK_SVG · CURRENCIES{RATES} · CURRENCY_ORDER · SWATCHES · DENSITY 3 · INTER_STACK/SERIF_STACK · LOOKS 6 · SCENARIOS 6 · SCEN_ORDER · TOGGLES 4 · CODE_NAME
    ├─ 3     pricing engine — cloneTiers · tokensFor(s) · roundMoney/convertUSD/priceFor/annualTotalFor · priceInfo(tier,s,SC) · featBullets(SC,i) · visibleTiers(s) · cardHtml · gridHtml · matrixHtml · buildPricingCSS(s, live) — 단일 출처 CSS 생성기
    ├─ 4     export — resolveVars · tiersForExport/matrixForExport/configForExport · exportCSS · sq/jsVal/objLines/tierLinesOf/matrixLinesOf · fontListOf · exportReact(s) · exportTailwind(s) · codeOf(kind)
    ├─ 5     상태·정규화 — KEY_STATE/KEY_PRESETS/KEY_THEME, numOr, cleanTier, cleanTiers, defaultState, cleanState, loadPresets, savePresets, 전역 S/uiCode/uiTier/MY_PRESETS
    ├─ 6     DOM refs
    ├─ 7     UI 빌더 — buildScenarioTiles · lookPreview · buildLookGrid · buildToggles · buildSwatches · setRangeFill
    ├─ 8     스테이지 렌더 — syncHeaderCopy · renderPricing(animate) · retriggerPop · detailLine · syncFeed · flashFeed
    ├─ 9     컨트롤 동기화 — activeTier · syncTierTabs · syncTierEditor · syncControls · applyLiveCSS · refreshCode · afterChange(opts)
    ├─ 10    Actions — saveNow/saveSoon · setTheme/toggleTheme · applyScenario · applyLook · setBilling/toggleBilling · setCurrency · setDiscount · setLayout · setTiersCount · setDensity · setRadius · setAccent · setShowMatrix · selectTier · onTierProp · onTierPrice · setHighlight · renderPresets/savePreset/applySavedPreset/deleteSavedPreset · copyCode/downloadCode · replayRoll
    ├─ 11    wire() — 이벤트 위임 · 스테이지 도메인 클릭(토글·CTA) · 전역 단축키
    └─ 12    init() · window.__pt 테스트 훅
```

## 파이프라인 (단일 출처)

```
S (state)
  scenario · look(0–5) · tiersCount(2|3|4) · currency(USD|KRW|EUR) · billing(monthly|annual) · discount(0–40)
  layout(standard|featured) · showMatrix · radius(6–28) · density(compact|default|airy) · accent(#rrggbb)
  showSavings · showPopular · showUnit · showGuarantee
  tiers[4] = { name, monthly(USD 기준가), badge, cta, highlight, custom, priceLabel, desc }   ← 항상 4개, 앞 tiersCount개만 표시

  ├─ tokensFor(S)   L=LOOKS[S.look] → canvas/surface/ink/line/shadow/borderW/btnStyle/eyebrowStyle/fontHead
  │                 accent=S.accent → accentInk=contrastInk(accent) · accentSoft/accentLine=hexA(accent, α)
  │                 featBg/FeatInk/FeatMuted/FeatLine/FeatBtnBg/FeatBtnInk/FeatBtnBorder (Neo-Brutal featAccentBg, Soft Tint 'tint' 그라데이션)
  │                 badge*/check*, featSolid(Tailwind용 단색 근사)
  ├─ priceInfo(tier, S, SC)  → { custom, label, sym, num, per, unit, total, free }   (스테이지·피드·React·Tailwind 공통 가격 로직)
  ├─ buildPricingCSS(S, live=true)   → <style id="livePricingCss"> (#ptStage 스코프, 헤더 주석 없음)
  ├─ buildPricingCSS(S, live=false)  → CSS 탭 + React export 안의 PRICING_CSS (헤더 주석 포함, 정확히 같은 문자열)
  ├─ exportTailwind(S)               → tailwind.config 확장 + 임의값 유틸리티 PricingTable.tsx (+ CONFIG·TIERS·MATRIX)
  └─ exportReact(S)                  → PRICING_CSS + CONFIG + TIERS + MATRIX + 헬퍼(roundMoney/priceFor/annualTotalFor/bulletsFor) + <PricingTable />

스테이지 DOM (정적 헤더 + 재렌더 본문)
  .pr-page > .pr-wrap > .pr-head(> .pr-eyebrow · .pr-title · .pr-sub · .pr-billing(> .pr-toggle[data-bill](> .pr-toggle-knob + .pr-tbtn×2) + .pr-save))
                       > #prGridHost > .pr-grid[data-count][data-layout] > article.pr-card(.pr-featured)(> .pr-badge · .pr-card-head(> .pr-plan + .pr-desc) · .pr-price-row(> .pr-cur + .pr-price + .pr-per | .pr-price.pr-custom-lbl) · .pr-unit · button.pr-cta · ul.pr-feats(> li > .pr-check + .t(> b + i.v)))
                       > #prMatrixHost > .pr-matrix > .pr-mx-scroll(> .pr-mx-head(> b×N+1) + .pr-mx-group + .pr-mx-row(> span×N+1))
                       > #prGuarantee
```

- **스테이지와 내보내기가 같은 CSS를 씁니다.** `afterChange() → applyLiveCSS()`가 `buildPricingCSS(S, true)` 결과가 `lastLiveCss`와 다를 때만 `<style id="livePricingCss">`를 갈아끼웁니다. `live` 모드는 `:root` → `#ptStage`(단, `#ptStage`는 `.stage` 자체), 모든 `.pr-*` 셀렉터에 `#ptStage ` 접두, `@media` 블록 안의 셀렉터에도 같은 접두가 붙습니다. `@keyframes pr-roll`/`pr-pop`은 전역 이름 하나만 사용.
- **헤더(토글·할인 알약·타이틀)는 정적 DOM**입니다. 토글이 상태 변경 때마다 innerHTML로 다시 그려지면 노브 슬라이드 트랜지션이 끊기기 때문입니다. `syncHeaderCopy()`는 `#prToggle.dataset.bill`, `.pr-tbtn.on`, `#prSave.hidden/textContent`, 시나리오 문구만 갱신하고, 가격·카드·매트릭스만 `#prGridHost`/`#prMatrixHost`에 다시 렌더합니다.
- **가격 롤**: `renderPricing(animate=true)`이면 `.pr-price/.pr-cur/.pr-per`(또는 custom 라벨)에 `.roll` 클래스를 붙여 `pr-roll`을 재생합니다. 요소가 새로 만들어지므로 애니메이션이 매번 처음부터 돕니다. 할인 알약은 요소가 유지되므로 `retriggerPop()`이 `animation:none → offsetWidth → ''`로 팝을 다시 트리거합니다.
- **`--pr-feat-bg`는 색 또는 `linear-gradient(...)`**: `background:var(--pr-feat-bg)`로 그대로 먹습니다. Soft Tint만 그라데이션을 쓰고, Tailwind 내보내기는 `featSolid = mixHex(accent, surface, .14)` 단색으로 근사합니다.
- **강조색 잉크 대비**: `contrastInk(hex)` = 상대휘도 0.46 초과면 `#111111`, 아니면 `#ffffff`. `S.accent`는 `applyLook()`이 `LOOKS[i].accent`로 덮어쓰고, 그 뒤 스와치/HEX/컬러피커가 바꿉니다.
- **통화·반올림**: `RATES = { USD:1, KRW:1380, EUR:0.92 }` 고정 환산. `roundMoney(v, 'KRW')`는 |v|≥100,000이면 1,000원, 그 외 100원 단위. USD/EUR은 정수 반올림. `priceFor()`는 `annual`일 때 `base*(1-discount/100)`, `annualTotalFor()`는 `base*12*(1-discount/100)`. `tiers[i].monthly`는 **USD 기준 월 정가**로 저장하고, 편집 필드(`#fPrice`)는 현재 통화 정가를 보여주며 입력값을 rate로 나눠 저장합니다.
- **무료 플랜**: `monthly === 0`이고 custom이 아니면 단위 문구가 `SC.freeLabel`("free forever" / "무료로 계속 사용")로 바뀝니다.
- **Custom 티어**: `custom:true`면 `priceLabel`("Custom"/"Let's talk"/"맞춤")을 큰 글씨로 표시하고, `#fPrice`는 비활성화되며 단위 문구는 `SC.customUnit`을 씁니다.
- **카드 불릿은 매트릭스에서 파생**: `featBullets(SC, i)`가 `SC.matrix`에서 값이 `'—'`이 아닌 첫 4행을 골라 `{ name, val('✓'는 빈 문자열) }`로 만듭니다. 매트릭스와 카드가 같은 데이터로 유지됩니다.
- **플랜 편집 필드**: `onTierProp()`이 활성 티어의 name/badge/cta/desc를 갱신, `onTierPrice()`가 현재 통화 입력을 USD로 환산. `setHighlight(idx, true)`는 다른 티어의 highlight를 모두 끕니다.

## 주요 함수 / 상수

| 함수 / 상수 | 역할 |
| --- | --- |
| `LOOKS` (6) | `{ name, dark, accent, canvas, surface, surface2, track, ink, ink2, muted, dim, line, lineStrong, cardShadow, featShadow, borderW, btnStyle('solid'\|'outline'), featBg(null\|'tint'\|hex), featInk, featMuted, featLine, featBtnBg, featBtnInk, featAccentBg, checkBg, checkFg, badgeBg, badgeFg, fontHead, titleWeight, titleTracking, eyebrowStyle('caps'\|'pill'\|'serif'), glow }`. 새 룩은 이 객체 하나만 추가하면 프리뷰·라이브 CSS·3종 내보내기가 자동 반영 |
| `SCENARIOS` (6) | 시나리오별 `icon, currency, tiersCount, eyebrow, title, sub, guarantee, unitLabel, perLabel, billedMonthly, billedAnnually, perYear, compareTitle, monthlyLabel, annualLabel, saveLabel, customLabel, customUnit, freeLabel, tiers[4], matrix[6]{ group, name, vals[4] }` |
| `DENSITY` (3) | compact / default / airy — `padY, padX, gap, stack, ctaH, featFs, featGap, titleFs, priceFs, wrapPad` → CSS 변수 `--pr-pad-y` 등 |
| `tokensFor(s)` | 룩 + 강조색 + 밀도에서 모든 색/그림자 토큰을 계산(스테이지·Tailwind 단색·CSS 공용) |
| `buildPricingCSS(s, live)` | 단일 출처 CSS 생성기. 토큰 → page/head/eyebrow/title/billing/toggle/save → grid/card/featured/badge/plan/desc/price/unit/cta/feats/check → matrix → guarantee → keyframes → reduced-motion → 900/620px 미디어쿼리. React 템플릿 리터럴에 들어가므로 백틱·`${`·`</script>` 금지 |
| `matrixHtml(s)` | `showMatrix`면 매트릭스 DOM, 아니면 `''`. 그룹 헤더는 이전 행과 group이 다를 때만, 추천 티어 열에는 `feat` 클래스 |
| `exportReact(s)` | `PRICING_CSS`(CSS 탭과 동일) + `CONFIG`/`TIERS`/`MATRIX`(현재 보이는 티어·잘린 매트릭스 스냅샷) + 헬퍼 + `<PricingTable />`. 문자열은 `sq()`로 작은따옴표·역슬래시 이스케이프 |
| `exportTailwind(s)` | 상단에 `tailwind.config.js` 확장 블록(색·radius·shadow·fontFamily·keyframes·animation), 아래에 `PricingTable.tsx`(월/연간 `useState`, `style={COLS}`로 그리드 열 지정, 그림자/글로우는 임의값·인라인) |
| `cleanState(raw)` | localStorage·프리셋·`setState`의 관문. look 0–5, tiersCount ∈ {2,3,4}, currency 화이트리스트, billing monthly\|annual, discount 5 단위 0–40, radius 6–28, density/layout 화이트리스트, accent `#rrggbb` 아니면 룩 기본값, 티어 4개로 정규화 + 하이라이트 단일화 |
| `afterChange(opts)` | `applyLiveCSS → renderPricing(opts.roll) → refreshCode → syncControls → syncFeed → saveSoon` |
| `applyScenario(key)` | 시나리오 전환: `S.tiers=clone(SC.tiers)`, `tiersCount`, `currency` 설정, `uiTier`=추천 티어, 롤 애니메이션 |
| `applyLook(i)` | 룩 변경 + `S.accent = LOOKS[i].accent` |
| `setBilling/setCurrency/setDiscount` | 가격·단위·총액 갱신(롤 애니메이션). `discount===0`이면 할인 알약 숨김 |
| `replayRoll()` | `syncHeaderCopy` + 카드 그리드를 roll=true로 다시 렌더 + `retriggerPop` |
| `window.__pt` | 테스트/콘솔 훅: `state, setState(patch), defaultState, cleanState, SCENARIOS, SCEN_ORDER, LOOKS, DENSITY, TOGGLES, CURRENCIES, SWATCHES, applyScenario, applyLook, setBilling, toggleBilling, setCurrency, setDiscount, setLayout, setTiersCount, setDensity, setRadius, setAccent, setShowMatrix, setTheme, toggleTheme, selectTier, onTierProp, onTierPrice, setHighlight, replayRoll, copyCode, downloadCode, toggleTab, codeKind, code(k), css(), liveCss(), liveCssText(), savePreset, applySavedPreset, deleteSavedPreset, presets(), priceOf(i), tiers(), feed(), activeTier(), saveNow` |

## 상태 모델

- 키: `localStorage['pts.state.v1']`(120ms 디바운스 `saveSoon` + `pagehide` → `saveNow`), `pts.presets.v1`(`{ name, state }` 최대 12개), `pts.theme.v1`(`<head>` 인라인 스크립트가 첫 페인트 전에 `data-theme` 복원).
- `S.tiers`는 **항상 4개**이고 `tiersCount`가 표시 개수를 정합니다. 시나리오 전환·프리셋 적용·`__pt.setState({scenario})`(tiers 미지정)는 시나리오 템플릿으로 티어를 채웁니다. 2 → 3 → 4로 늘리면 템플릿의 4번째(Enterprise / Agency / Family)가 나타납니다.
- `uiCode`('css'\|'tailwind'\|'react'), `uiTier`(0–3)는 UI 전용 상태(저장 안 함; `uiTier`는 하이라이트 티어에서 시작).
- **테마와 룩 구분**: `data-theme`(스튜디오 셸, `pts.theme.v1`)과 `S.look`(스테이지 요금제 페이지의 룩)은 별개입니다. Linear Midnight 룩은 스튜디오 테마가 라이트여도 스테이지가 다크입니다.
- 스테이지 헤더의 토글(`#prToggle [data-bill]`)은 `setBilling()`을 호출하고, 좌측 `#segBilling`과 같은 상태를 씁니다.

## 주의

- **`__pt.setState({scenario})`는 `tiers`를 넘기지 않으면 시나리오 템플릿으로 티어를 리셋**하고 `tiersCount`·`currency`도 시나리오 기본값으로 맞춥니다(명시 patch가 우선). 다른 patch만 주면 현재 `S`에 병합합니다.
- **입력 필드에 포커스가 있으면 `1–6`·`B`·`T`·`C` 단축키는 발동하지 않습니다.** 테스트에서 단축키를 누르기 전에는 `document.activeElement.blur()`를 하세요.
- **편집 필드 동기화 가드**: `syncTierEditor()`는 `document.activeElement`인 필드를 덮어쓰지 않습니다. 타이핑 중 실시간 반영은 `afterChange()`가 grid/code/feed만 갱신합니다.
- **가격 필드 표시**: `#fPrice`는 현재 통화의 **월 정가**(할인 전)를 보여줍니다 — 연간 모드에서도 29를 입력하면 annual 가격 23이 계산됩니다. KRW는 정수 원 단위(콤마 없음)로 표시됩니다.
- **하이라이트는 단일 선택**: `cleanTiers()`가 첫 번째 `highlight:true`만 남기고, `setHighlight(idx, true)`가 나머지를 끕니다. 전부 끄면 추천 카드가 없고 `detailLine()`은 첫 티어를 요약합니다. 티어 수를 줄여 하이라이트가 숨겨져도 `S.tiers`의 값은 유지됩니다.
- **스테이지 스크롤**: `.stage#ptStage`는 `overflow:hidden`, 그 안의 `.pr-scroll`이 세로 스크롤(thin scrollbar)입니다. 기본 상태(3 tiers · default · featured · matrix on)는 1600×1028에서 `scrollHeight === clientHeight`로 전체가 한 화면에 들어갑니다. Airy 밀도·4 tiers 등에서는 스테이지 안에서 스크롤됩니다. 좌우 레일은 1600×1028에서 내부 스크롤 0(`#railLeft`/`#railRight`의 `scrollHeight <= clientHeight`).
- **미디어쿼리**: 생성 CSS의 `@media (max-width: 900px)`는 3·4열 그리드를 2열로, featured lift를 해제하고, `620px`에서 1열·타이틀 축소·매트릭스 패딩 축소. 앱 셸 미디어쿼리(1180 / 760 / 420)와는 별개입니다.
- **React/Tailwind 내보내기 스냅샷**: `TIERS`는 현재 보이는 `tiersCount`개, `MATRIX`의 `vals`도 그 개수만큼 잘립니다. `CONFIG.currency`·`discount`·`layout`·표시 플래그가 현재 상태를 반영합니다(통화 전환 UI는 컴포넌트에 넣지 않고 `defaultBilling` 토글만 상태로 가집니다).
- **문자열 이스케이프**: 사용자가 입력한 플랜 이름·설명은 `sq()`로 `\`와 `'`를 이스케이프한 뒤 TS 내보내기에 들어갑니다. CSS에는 사용자 문자열이 들어가지 않습니다.
- **CSS 문자열 제약**: `buildPricingCSS` 출력에는 백틱·`${`·`</script>`가 없어야 합니다(`PRICING_CSS` 템플릿 리터럴·인라인 스크립트 안전 — 테스트에서 검증).
- **Playwright**: 클립보드는 `context.grant_permissions(['clipboard-read','clipboard-write'])`, 다운로드는 `page.expect_download()`, reduced-motion은 `page.emulate_media(reduced_motion='reduce')`. 손상된 `localStorage` 테스트는 `Storage.prototype.setItem`을 잠시 막아 `pagehide`의 `saveNow`가 덮어쓰지 않게 하고 reload 후 새 realm에서 복원합니다. 숨은 체크박스(`#togMatrix`, `#togHighlight`, data-tog)는 `label.tog:has(...)`를 클릭해 토글합니다.

## 다음 확장 아이디어

- **티어별 기능 목록 편집**: 지금은 매트릭스(`SC.matrix`)가 카드 불릿의 원천인데, 활성 티어 탭에서 행별 값(`✓`/`—`/텍스트)을 편집하는 인스펙터를 추가하면 카드와 매트릭스가 함께 바뀝니다.
- **월/연간 외 결제 주기**: 분기·격년 토글(4-state), `discount`를 주기별로 두거나 "2개월 무료" 같은 문구 옵션.
- **통화 환율 입력**: 고정 `RATES`를 컨트롤로 노출하고, 통화별 반올림 규칙을 `CURRENCIES[code].round`로 옮기기.
- **추가 룩**: `LOOKS`에 객체 하나만 추가(예: GitHub Dark, Catppuccin, macOS Sequoia, Terminal Mono) — `featBg:'tint'`, `featAccentBg`, `btnStyle:'outline'`, `eyebrowStyle:'pill'|'serif'` 조합으로 개성 만들기.
- **내보내기 확장**: Vue SFC / Svelte 컴포넌트, shadcn/ui + Radix ToggleGroup 버전, Next.js metadata·JSON-LD `Product`/`Offer` 스키마 생성, 통화 전환 UI가 포함된 React 컴포넌트(`currency` state).
- **접근성 강화**: 토글에 `role="switch"`·`aria-checked`, 카드에 `aria-labelledby`, 매트릭스에 `<table>`/`scope` 구조, 포커스 링 스타일.
- **공유/저장**: 현재 상태를 URL 해시에 담아 퍼머링크 공유, PNG/OG 스냅샷(Day 17 스튜디오와 연결).
- **표시 옵션**: 카드별 강조 기능 개수(3–6), 월/연간 가격을 둘 다 병기("$29 $23/mo"), 연 총액 숨김, 통화 기호 위치(€ 후치) 설정.
