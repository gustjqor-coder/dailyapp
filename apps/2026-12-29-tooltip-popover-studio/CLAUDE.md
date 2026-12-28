# CLAUDE.md — Tooltip & Popover Studio (Day 27)

이 문서는 Claude Code에서 이 앱을 이어서 확장할 때를 위한 구조·규약·다음 아이디어 메모입니다.

## 한눈에 보기
- **단일 파일** `index.html` 하나로 동작합니다 (외부 빌드·CDN·네트워크 요청 0).
- 구성: `[앱 셸 CSS]` + `[가짜 페이지/스테이지 크롬 CSS]` + `[HTML 골격]` + `<script>`(데이터 → 토큰 → `buildTooltipCSS()` → export 3종 → 상태/렌더/이벤트 → `window.__tp` 테스트 훅).
- Inter·JetBrains Mono는 woff2 서브셋을 base64로 심어 `@font-face`로 주입합니다(`INTER_B64`, `JB_B64` → `injectFonts()`).
- 테스트·스크린샷은 Playwright Chromium (`file://`로 열어 검증). 검증 스크립트는 워크스페이스 `.tmp/day27/verify.py`(119 체크), `finalshot.py` 참고.
- 소스 빌드: `.tmp/day27/part1.html`(헤드·CSS·body) + `app.js` 를 `build.py` 가 합쳐 `index.html` 생성(폰트 base64 치환 `__INTER__`/`__JB__`).

## 핵심 불변식 (깨면 안 되는 것)
1. **단일 출처 CSS**: `buildTooltipCSS(S, live)` 하나가 세 곳을 만든다.
   - `live = true` → `#tpStage` 스코프로 `<style id="liveTpCss">`에 주입(스테이지 라이브 CSS). `#tpStage` 안의 가짜 페이지(`.tpg-page`)도 같은 토큰을 상속받는다.
   - `live = false` → CSS 탭 내용.
   - React export의 `TOOLTIP_CSS` 템플릿 리터럴 = `safeTpl(buildTooltipCSS(S, false))` → **CSS 탭과 바이트 단위 동일**. `exportReact()`가 ``export const TOOLTIP_CSS = `…`;`` 를 **한 줄에서** 조립한다.
   - 헤더 주석 문구는 live/export 가 **같아야** 한다(de-scope 비교). 모든 주석은 `/* … */` 로 닫는다.
   - 라이브 CSS와 export CSS 차이는 ① 스코프 접두사(`#tpStage `, `:root` 대신 `#tpStage`) ② 맨 끝 `#tpStage[data-reduced="1"] …{transition:none}` 1줄뿐이어야 한다.
   - 새 스타일은 반드시 `buildTooltipCSS()` 안에만 추가하고, 앱 셸 CSS(part1.html 의 chrome)와 클래스가 겹치지 않게 한다(`.tp-*` 는 빌더 전용, `.tpg-*` 는 가짜 페이지 전용, 셸은 `.scn/.side/.look/.mot/...`).
   - CSS에는 백틱·`${`·`</script>`를 넣지 않는다.
2. **토큰은 `--tp-*` 접두사**: `tokensFor(S)`가 룩·강조색·사이즈·모션·offset·radius에서 모든 토큰을 계산한다.
   - `--tp-surface / --tp-surface2 / --tp-ink / --tp-ink2 / --tp-muted / --tp-line / --tp-canvas / --tp-canvas-grad / --tp-accent*` · `--tp-border-w` · `--tp-radius` · `--tp-shadow` · `--tp-surface-blur`(Soft Glass `blur(18px) saturate(1.5)`)
   - `--tp-maxw / --tp-fs / --tp-title-fs / --tp-meta-fs / --tp-padx / --tp-pady / --tp-btn-h / --tp-arrow-size` = SM 230 · MD 300 · LG 370
   - `--tp-offset`(0–24) · `--tp-dur / --tp-ease / --tp-shift / --tp-s0` (모션 3종)
   - 룩별 강조 규칙(Neo-Brutal 하드 섀도·2px 보더·제목 800, Editorial 세리프 제목 600)은 빌더 끝의 `if (L.key === …)` 블록에서 규칙으로 추가한다.
3. **열림/닫힘은 `data-open` + `visibility` + transform**:
   - `.tp-bubble{opacity:0; visibility:hidden; pointer-events:none; transform: translate(calc(var(--tp-tx) + var(--tp-sx)), calc(var(--tp-ty) + var(--tp-sy))) scale(var(--tp-s0)); transition: transform …, opacity …, visibility 0s linear var(--tp-dur)}`
   - `.tp-wrap[data-open="true"] .tp-bubble{opacity:1; visibility:visible; pointer-events:auto; transform: translate(var(--tp-tx), var(--tp-ty)) scale(1); transition: … , visibility 0s}`
   - 배치: `[data-side="top"] .tp-bubble{bottom: calc(100% + var(--tp-offset)); --tp-sy: var(--tp-shift)}` 등 4면. 닫힘 이동 방향은 `--tp-shift` 부호로 면마다 반대.
   - 정렬: `[data-align="start|center|end"]` 가 `left/right`(상·하) 또는 `top/bottom`(좌·우) + `--tp-tx/--tp-ty`(center면 `-50%`) + `transform-origin` 을 정한다.
   - 화살표(`.tp-arrow`)는 45° 회전 사각형. 면마다 보이는 두 변에만 보더를 주고(`top` → `border-right/bottom`), 정렬에 따라 `left/right` 또는 `top/bottom: 18px`, center면 `50%` + `-size/2` 마진. `data-arrow="0"` 이면 `display:none`.
   - 버블 최대 폭: `max-width: min(var(--tp-maxw), var(--tp-avail, 99rem))`. `--tp-avail` 은 스테이지 맞춤용(아래 5번), export 에서는 미설정이라 `--tp-maxw` 가 그대로 쓰인다.
   - `Instant Snap` 은 `--tp-dur: 0ms` + `linear` — 규칙은 공유하고 토큰만 바꾼다.
4. **마크업·ARIA**:
   - `.tp-wrap[data-side][data-align][data-open][data-arrow]` 안에 `<button class="tp-trigger">` + `<div class="tp-bubble" id="tpPop">`.
   - 툴팁형(`SCENARIOS[k].kind === 'tooltip'`: toolbar · korean): 버블 `role="tooltip"`, 트리거 `aria-describedby="tpPop"`(aria-expanded 없음).
   - 팝오버형(`kind === 'dialog'`: inlineInfo · hovercard · richActions · tour): 버블 `role="dialog"` + `aria-label=시나리오명`, 트리거 `aria-expanded`(open 상태) · `aria-controls="tpPop"` · `aria-haspopup="dialog"`(aria-describedby 없음).
   - `applyAria()` 가 모드 전환 시 반대쪽 속성을 제거한다. `renderBubble()` 은 innerHTML(화살표 span + 내용)과 role/aria-label 을 다시 칠한다.
   - 트리거에는 항상 `aria-label = SC.triggerAria`.
5. **스테이지 맞춤(`fitAvail()`) — 앱 전용, export CSS 불변**:
   - ① 가로: 면/정렬에 따라 스테이지 안 남는 폭을 계산해 `#tpPop` 에 `--tp-avail: Npx`(최소 90) 설정 → 버블이 줄어들며 줄바꿈.
   - ② 세로: `--tp-avail` 적용 후의 `pop.offsetHeight` 로 버블 상·하단을 계산해 스테이지 밖으로 나가면 `#tpPage` 에 `--tpg-shift: Npx` 설정(`.tpg-inner{transform: translateY(var(--tpg-shift,0px))}`). 순서를 바꾸면(폭 적용 전 높이로 계산) 세로 보정이 틀어짐.
   - `afterChange()` 끝과 `resize`(80ms 디바운스)에서 호출. `tpWrap` 의 rect 는 x만 쓰므로 shift 후에도 가로 계산은 그대로.
   - 좁은 화면(≤760px)에서는 `.tp-host` 클래스가 붙은 앵커 행을 `data-side` 에 따라 `justify-content: flex-end/flex-start/center` 로 밀고, 장식 요소(`.tpg-toolbar .tpg-tgrp`, `.tpg-composer`, `.tpg-time`, `.tpg-mail-foot .tpg-btn`, `.tpg-actions .tpg-btn.ghost`, `.tpg-helpbtn span`, `.tpg-row .tpg-switch`, `.tpg-rowtitle b`)를 숨겨 앵커를 면 쪽으로 옮긴다.
6. **실측 스트립(`measureTip`)**: `pop.offsetTop/offsetLeft` 는 `.tp-wrap` 기준(offsetParent). gap 은 `top: -(pop.offsetTop + pop.offsetHeight)` · `bottom: pop.offsetTop - wrap.offsetHeight` · `left: -(pop.offsetLeft + pop.offsetWidth)` · `right: pop.offsetLeft - wrap.offsetWidth`. transform 은 offsetTop 에 영향 없음.
7. **트리거·타이머**:
   - `bindWrap()` 이 새 wrap 에 mouseenter/mouseleave/focusin/focusout/click 리스너를 건다(페이지 재빌드 때마다 새로 부착).
   - hover 모드: `scheduleOpen`(열림 딜레이) / `scheduleClose`(닫힘 딜레이). focus 모드: focusin/focusout. hover 모드도 키보드 포커스로 열림. click 모드: 트리거 클릭만 토글.
   - `focusin` 은 Click 모드에서 열지 않는다. `focusout` 은 `rebuilding`(페이지 innerHTML 교체 중) · `!wrap.isConnected` · `wrap.contains(e.target)` 가 아니면 무시 — 재빌드가 blur 를 만들어 닫아버리는 버그를 막는 가드(day27 에서 실제로 겪음).
   - Escape(전역 keydown): 열려 있으면 닫고, 포커스가 스테이지 안이었으면 트리거로 복귀. 그 외 단축키 `T` `R` `C` `1–6` (입력창 안에서는 무시).
   - 바깥 클릭(문서 click): 대상이 `#tpStage` 안이고 `#tpWrap` 밖일 때만 닫음(레일 조작은 유지).
   - `openTimer/closeTimer` 는 `openTip/closeTip/afterChange/replayTip` 에서 `clearOpenTimer/clearCloseTimer` 로 정리.
8. **리플레이(`replayTip`)**: 열림 → 닫고 `(reduce ? 0 : dur) + 140ms` 뒤 다시 연다. `cancelReplay()` 가 `replayToken` 을 올려 예약 취소. 닫힌 상태면 바로 열기만.
9. **시나리오 데이터 → 두 갈래 렌더**:
   - 스테이지: `pageHtml(key)`(가짜 페이지 + `anchorHtml(key)`) · `bubbleInnerHtml()`(버블 내용). `TRIGGER_UI[key] = {cls, html}` 가 트리거 모양, `SCENARIOS[key].tip` 또는 `.pop` 이 내용.
   - export: `bubbleJsx(key)` (React JSX) · `triggerJsx(key)` — 같은 데이터를 React/Tailwind `DemoTooltip` 에 재사용. 시나리오를 추가하면 `SCENARIOS` · `TRIGGER_UI` · `pageHtml` · `bubbleInnerHtml` · `bubbleJsx` · `triggerJsx` · `TRIGGER_TEXT` · `SCN_ORDER` · 타이틀/필터 등을 함께 추가.
   - 투어 단계(`tourStep`), `followed`, `pinned` 는 데모용 모듈 변수(프리셋에 저장하지 않음, `applyScenario/setState` 에서 `tourStep = 1`).
   - 버블 안 액션은 `#tpPage` 위임 클릭 → `onBubbleAction(act)` (`data-tpact="link|follow|pin|copy|next|back"`). 재렌더 후 같은 `data-tpact` 에 포커스를 되돌린다.
10. **다운로드 파일명**: `tooltip.css` / `tooltip.tailwind.tsx` / `Tooltip.tsx` (`DL_NAME`). Tailwind export는 현재 면/정렬의 위치·화살표 클래스를 `twPos(S)`/`twArrow(S)` 로 구워 넣는다. React export는 `--tp-offset` 만 인라인 style(`as React.CSSProperties`)로 덮어쓴다.

## 상태 스키마 (`S`, `cleanState()` 참고)
```js
{
  scenario: 'toolbar' | 'inlineInfo' | 'hovercard' | 'richActions' | 'tour' | 'korean',
  side: 'top' | 'bottom' | 'left' | 'right',
  align: 'start' | 'center' | 'end',
  trigger: 'hover' | 'click' | 'focus',
  openDelay: 0..600 (step 10), closeDelay: 0..600 (step 10),
  look: 0..5,                 // 0 Stripe Clean … 5 Editorial Paper
  motion: 'spring' | 'fade' | 'snap',
  size: 'sm' | 'md' | 'lg',   // 최대 폭 230 / 300 / 370
  radius: 0..24,
  accent: '#rrggbb',
  offset: 0..24,
  arrow: boolean,
  reduce: boolean,            // prefers-reduced-motion 시뮬레이션
  open: boolean
}
```
- `localStorage`: `tps.state.v1`(상태) · `tps.presets.v1`(프리셋, 최대 12개) · `tps.theme.v1`(스튜디오 테마).
- `afterChange({rebuild, bubble})`: `rebuild` 면 `tpPage.innerHTML = pageHtml(S.scenario)` + `bindWrap()` + `renderBubble()`, `bubble` 면 버블만 재렌더. 그 밖에는 `applyLiveCSS()` → `applyStageTheme()`(데이터 속성 + `fitAvail()`) → `syncOpen()` → `updateSpec()` → `updateCurve(false)` → `refreshCode()` → `syncControls()` → `saveSoon()`.

## 파일 내 섹션 지도
| 섹션 | 주요 함수 |
| --- | --- |
| 1. Basics | `$`, `$$`, `clamp`, `esc`, `snack`, `copyText`, `downloadFile`, `isHex/normHex/hexA/lumOf/contrastInk`, `sq`, `escAttr` |
| 2. Data | `ICON_PATHS`, `SIZES`, `SIDES`, `ALIGNS`, `MOTIONS`, `TRIGGERS`, `LOOKS`, `SCENARIOS`, `TRIGGER_UI`, `TRIGGER_TEXT`, `DL_NAME` |
| 3. CSS builder | `motionOf`, `tokensFor`, `buildTooltipCSS(S, live)` |
| 4. Export | `safeTpl`, `jsxText`, `bubbleJsx`, `triggerJsx`, `twPos`, `twArrow`, `exportTailwind`, `exportReact`, `codeOf` |
| 5–6. State | `cleanState`, `loadPresets`, `savePresets` |
| 7–8. DOM/빌더 | `buildScenarioTiles`, `buildSideGrid`(미니 면 다이어그램), `lookPreview`(미니 버블+화살표 썸네일), `buildLookGrid`, `buildMotGrid`, `buildToggles`(reduce·arrow), `buildSwatches` |
| 9. Stage | `anchorHtml`, `tbtn`, `pageHtml`, `bubbleInnerHtml` |
| 10. Helpers | `flashFeed`, `measureTip`, `updateMeasure`, `fitAvail`, `updateSpec`, `curvePoints`, `updateCurve`, `sweepCurve`, `applyLiveCSS`, `applyStageTheme` |
| 11. Render/Open | `refreshRefs`, `applyAria`, `renderBubble`, `syncOpen`, `openTip/closeTip/toggleTip`, `scheduleOpen/scheduleClose`, `replayTip`, `bindWrap` |
| 12–13. Controls/Actions | `syncControls`, `refreshCode`, `afterChange`, `applyScenario/applySide/setAlign/setOffset/setArrow/setTrigger/setOpenDelay/setCloseDelay/applyLook/setMotion/setSize/setRadius/setAccent/setReduce`, 프리셋, 복사/다운로드, `onBubbleAction` |
| 14–15. Wiring/Init | 위임 클릭(버블 액션·바깥 클릭), 탭/프리셋, 전역 키(Escape·단축키), `window.__tp` 테스트 훅 |

## 내보내기 세부
- **React TSX**: `TOOLTIP_CSS`(CSS 탭과 바이트 일치) → `TIP_SIDE/ALIGN/OFFSET/ARROW/TRIGGER/OPEN_DELAY/CLOSE_DELAY` → `Icon`(`ICON_PATHS` 12종) → `Tooltip`(useId 팝오버 id, Hover/Click/Focus + 딜레이 타이머, Escape·바깥 mousedown, `aria-describedby`/`aria-expanded`/`aria-controls`/`aria-haspopup`) → `DemoTooltip`(현재 시나리오 버블 JSX, `<style>{TOOLTIP_CSS}</style>`).
- **Tailwind**: `tailwind.config.js` extend(colors `tp-*` · borderRadius `tp` · boxShadow `tp` · transitionTimingFunction/Duration `tp` · maxWidth `tp`) → `Tooltip.tsx`(클래스 상수 `WRAP/BUBBLE/ARROW/TRIGGER`, `group` + `group-data-[open=true]:` 변형, 현재 면/정렬 위치·화살표 클래스, `motion-reduce:transition-none`) → `DemoTooltip`.
- **CSS**: `:root` 토큰 + 규칙. 면 4종·정렬 3종·콘텐츠 블록 전부가 상태와 무관하게 포함되고, 토큰·치수·offset·duration/easing·룩별 규칙만 현재 상태를 따른다.

## 다음 확장 아이디어
- 시나리오 문구·항목을 UI에서 직접 편집(현재는 `SCENARIOS` 데이터 고정) + 커스텀 시나리오 1개
- 자동 플립(공간이 없으면 반대 면으로 뒤집기 — 지금은 `--tp-avail` 폭 축소·세로 shift 로만 맞춤)
- `delayGroup` / hoverable tooltip(버블로 마우스가 넘어가도 유지) 옵션, `aria-live` 토스트형 안내
- 포커스 트랩 없는 팝오버용 바깥 클릭·`Esc`·`Tab` 순서(트리거 다음에 버블 액션) 검증 강화
- 모션에 `Scale Bounce` · `Slide` 추가(토큰 `--tp-shift/--tp-s0/--tp-dur/--tp-ease`)
- `prefers-color-scheme` 자동 감지 + 룩별 다크 변형
- 내보내기에 Popper/Floating UI 어댑터 스니펫, Storybook stories, Playwright 테스트 스니펫 추가
- 화살표 크기·오프셋(앵커 기준 화살표 인셋) 슬라이더, 다중 앵커 데모(한 페이지에 툴팁 여러 개)

## 검증 메모
- `.tmp/day27/verify.py` — **119개 체크**. `LD_LIBRARY_PATH=/workspace/.tmp/sysroot/usr/lib/x86_64-linux-gnu TMPDIR=/workspace/.tmp python3 verify.py`
- `.tmp/day27/finalshot.py` — 1600×1028 DPR 2 대표 스크린샷 → `downloads/daily-app-2026-12-29.png` & 앱 `preview.png` (Tour Callout · Bottom · Center · Stripe Clean · Spring Pop · MD · r12 · offset 10)
- 유의: `transition-duration` 은 transform/opacity/visibility 세 값이라 `'0.32s, 0.32s, 0s'` 처럼 콤마 목록으로 나온다(첫 값으로 비교). `transitionTimingFunction` 도 `'cubic-bezier(...), cubic-bezier(...), ease'`.
- `.tp-badge` 등은 `text-transform: uppercase` 라 `inner_text()` 가 대문자로 나온다 — 비교는 `textContent` 로.
- `accentColor`(`input[type=color]`)는 `.value = '#0ea5e9'` 후 `input` 이벤트를 보내면 반영된다.
- 가짜 페이지의 자손 선택자(예: `.tpg-row span`, `.tpg-cmeta > span`)가 `.tp-wrap`·`.tp-bubble` 안의 span 을 잡으면 `overflow:hidden`·`white-space:nowrap` 이 상속돼 버블이 잘리거나 줄바꿈이 깨진다 — 페이지 CSS는 반드시 클래스/직계 자식으로 스코프할 것(day27 에서 `.tpg-row span` 때문에 inlineInfo 버블이 사라졌음).
- 페이지 innerHTML 을 갈아끼울 때 포커스가 트리거에 있으면 blur(`focusout`)가 동시에 발생해 hover/focus 모드에서 버블이 닫힌다 — `rebuilding` 가드로 무시한다.
- `afterChange({rebuild:true})` 로 `#tpWrap` 이 새로 만들어지므로 좌표는 매번 `rect('#tpWrap')` 로 다시 읽을 것. 스테이지 rect 는 1px 보더 안쪽(패딩 박스)이 아니라 보더 박스 기준 `getBoundingClientRect` 를 쓴다(버블 맞춤 계산도 동일).
- 이 리눅스 헤드리스 환경에서 Editorial Paper의 세리프 스택은 `Iowan Old Style → … → Noto Serif CJK KR` 중 잡히는 폰트로 렌더된다(검증은 font-family 문자열에 serif 포함 여부로 확인).
