# CLAUDE.md — Stepper & Wizard Studio (Day 28)

이 문서는 Claude Code에서 이 앱을 이어서 확장할 때를 위한 구조·규약·다음 아이디어 메모입니다.

## 한눈에 보기
- **단일 파일** `index.html` 하나로 동작합니다 (외부 빌드·CDN·네트워크 요청 0).
- 구성: `[앱 셸 CSS]` + `[스테이지 크롬·레이아웃 타일 CSS]` + `[HTML 골격]` + `<script>`(데이터 → 토큰 → `buildStepperCSS()` → export 3종 → 상태/렌더/이벤트 → `window.__sw` 테스트 훅).
- Inter·JetBrains Mono는 woff2 서브셋을 base64로 심어 `@font-face`로 주입합니다(`INTER_B64`, `JB_B64` → `injectFonts()`).
- 테스트·스크린샷은 Playwright Chromium (`file://`로 열어 검증). 검증 스크립트는 워크스페이스 `.tmp/day28/verify.py`(191 체크), `finalshot.py`, `gallery.py`, `mobile.py` 참고.
- 소스 빌드: `.tmp/day28/part1.html`(헤드·CSS·body) + `app_a.js` + `app_b.js` + `app_c.js` 를 `build.py` 가 합쳐 `index.html` 생성(폰트 base64 치환 `__INTER__`/`__JB__`).

## 핵심 불변식 (깨면 안 되는 것)
1. **단일 출처 CSS**: `buildStepperCSS(S, live)` 하나가 세 곳을 만든다.
   - `live = true` → `#swStage` 스코프로 `<style id="liveSwCss">`에 주입(스테이지 라이브 CSS). `#swStage` 안의 가짜 페이지(`.swg-*`)도 같은 토큰을 상속받는다.
   - `live = false` → CSS 탭 내용.
   - React export의 `STEPPER_CSS` 템플릿 리터럴 = `safeTpl(buildStepperCSS(S, false))` → **CSS 탭과 바이트 단위 동일**.
   - 헤더 주석 문구는 live/export 가 **같아야** 한다(de-scope 비교). 모든 주석은 `/* … */` 로 닫는다.
   - 라이브 CSS와 export CSS 차이는 ① `#swStage ` 스코프 접두사(`:root` 대신 `#swStage`) ② 맨 끝 `#swStage[data-reduced="1"] …{transition:none;animation:none}` 1줄뿐이어야 한다.
   - `@keyframes swIn` 은 스코프하지 않는다(live/export 동일 문자열).
   - 새 스타일은 반드시 `buildStepperCSS()` 안에만 추가하고, 앱 셸 CSS(part1.html)의 클래스와 겹치지 않게 한다(`.sw-*` 는 빌더 전용, `.swg-*` 는 가짜 페이지 전용, 셸은 `.scn/.lay/.look/.mot/.spec/.feed/...`).
   - CSS에는 백틱·`${`·`</script>`를 넣지 않는다.
   - CSS 안에 `@media (max-width: 640px)`(세로 레이아웃 1열·rows 1열)와 `@media (prefers-reduced-motion: reduce)`가 포함된다.
2. **토큰은 `--sw-*` 접두사**: `tokensFor(S)`가 룩·강조색·사이즈·모션·radius에서 모든 토큰을 계산한다.
   - `--sw-font / --sw-font-head / --sw-mono / --sw-fw` · `--sw-canvas / --sw-canvas-grad / --sw-surface / --sw-surface2 / --sw-ink / --sw-ink2 / --sw-muted / --sw-line` · `--sw-accent / --sw-accent-ink / --sw-accent-soft` · `--sw-good|warn|bad` 와 `-soft`·`-ink` · `--sw-border-w / --sw-radius / --sw-shadow / --sw-surface-blur`
   - `--sw-marker / --sw-label-fs / --sw-fs / --sw-card-title-fs / --sw-btn-h / --sw-card-pad` = SM 24 · MD 30 · LG 36
   - `--sw-dur / --sw-ease / --sw-pop` (모션 3종: fill 280ms pop 1.04 · spring 380ms pop 1.12 · snap 0ms pop 1)
   - **radius 0–999**: 마커는 `border-radius: var(--sw-radius)` 그대로(999면 원), 카드는 `min(var(--sw-radius), 32px)`, 버튼은 `min(var(--sw-radius), var(--sw-btn-h))`, 행·알림은 `min(...,14px/12px)`로 캡. 기본 Stripe Clean/Soft Pill 은 `sigRadius: 999`.
   - 룩별 강조 규칙(Neo-Brutal 하드 섀도·2px 보더·800 제목, Editorial 세리프, Soft Pill 마커 blur, Linear 완료 마커 글로우)은 빌더 끝의 `if (L.key === …)` 블록에서 규칙으로 추가한다.
3. **레이아웃 4종은 `.sw-root[data-layout]` 로만 갈린다**:
   - DOM 공통 구조: `.sw-root > ol.sw-steps(role=list) > li.sw-step(data-i, data-state=done|current|todo, data-status=none|warning|error, data-locked=1) > button.sw-stepbtn(data-swstep, aria-current=step, aria-disabled, tabindex)` 안에
     `.sw-rail(.sw-marker(.sw-mnum · .sw-mchk · .sw-mdot · .sw-malt) + .sw-conn > i)` + `.sw-lab(.sw-label + .sw-desc)` + `.sw-seg > i`, 그리고 `.sw-card > .sw-ind + .sw-cardbody`.
   - **top**: `.sw-step{flex:1}` · 버튼 column · `.sw-conn` 가로 2px · 완료 단계에서 `i{transform:scaleX(1)}` · 마지막 `.sw-conn{display:none}`.
   - **compact**: 마커 행만 최대 440px 중앙, `.sw-lab{display:none}`, `.sw-ind{display:flex}`(카드 상단), `.sw-cardkicker{display:none}`(중복 제거).
   - **vertical**: `.sw-root{display:grid;grid-template-columns:minmax(130px,190px) minmax(0,1fr)}` · `.sw-steps{flex-direction:column;height:100%}` · `.sw-rail` 세로 · `.sw-conn` 2px 세로(`scaleY`). ≤640px에서 1열로 쌓임.
   - **segmented**: `.sw-rail,.sw-lab{display:none}` · `.sw-seg` 6px 바(완료 `scaleX(1)`, 현재 `scaleX(.55)`, 경고/오류 색상) · `.sw-ind{display:flex}`.
4. **마커 3종은 `.sw-root[data-marker]`**:
   - `check`: 완료 단계에서 `.sw-mnum{display:none}` + `.sw-mchk{display:inline-flex}`, 그 외 `.sw-mnum`.
   - `number`: 항상 `.sw-mnum`(완료도 숫자, 강조색 채움).
   - `dot`: `.sw-mnum{display:none}` + `.sw-mdot{display:block}` 크기 `marker*.3`.
   - **상태 글리프**: 현재 단계가 warning/error면 `.sw-marker > span:not(.sw-malt){display:none}` + `.sw-marker > span.sw-malt{display:inline}`.
     ⚠️ selector 명시도 함정: `> span`(5클래스+요소)만으로 숨기면 `> .sw-malt`(5클래스)가 밀려 "!"가 안 보임(Day 28에 실제로 겪음). `:not(.sw-malt)` 를 쓰고 쇼 규칙도 `> span.sw-malt` 로 맞춰 같은 명시도 + 뒤 순서로 만든다.
     ⚠️ flex 컨테이너 안 자식의 computed `display` 는 blockified(`inline-flex`→`flex`, `inline`→`block`)로 나온다 — 테스트는 `!== 'none'` 로 확인할 것.
5. **단계 렌더/동기화**:
   - `pageHtml(key)` 가 `.swg-top`(앱 크롬) + `.swg-body > .swg-inner`(kicker·h1·sub·`#swRoot`)를 만들고, `#swRoot` 안에는 `stepsHtml()` + `#swCard`(`#swInd` + `#swCardBody`)가 들어간다. 시나리오 변경(`afterChange({rebuild:true})`) 때만 `swPage.innerHTML` 를 통째로 교체한다.
   - `syncStage()` 는 DOM 을 유지한 채 각 `li` 의 `data-state/data-status/data-locked`·버튼 `aria-current/aria-disabled/tabindex/aria-label`·`#swInd`·`#swCardBody` 를 갱신한다. 이렇게 해야 연결선·마커 transition 이 상태 변화에 대해 실제로 재생된다.
   - `#swCardBody` 는 innerHTML 교체 후 `style.animation='none' → reflow → ''` 로 `swIn` 애니메이션을 재시작한다.
   - `swStage.dataset`(`reduced/look/layout/marker/size/motion`)는 `syncStage` 에서 세팅.
6. **이동·잠금**:
   - `goStep(i, source)` — 클릭/키보드 점프용. `S.lockFuture && i > S.step` 이면 피드에 `locked` 메시지를 띄우고 `false` 반환. 성공 시 `S.status='none'` 으로 초기화.
   - `nextStep()` — 잠금과 무관하게 한 단계 전진(`lockFuture` 는 "점프 잠금"이지 진행 잠금이 아님). 마지막 단계에서는 `finishSteps()`(처음으로 리셋 + `Finished` 피드).
   - `prevStep()` / `resetSteps(source)` / `stepFromKey(dir)`(←/→/Home/End; 스텝퍼 안에 포커스가 있으면 새 단계 버튼으로 포커스 이동).
   - `replayProgress()` — `cancelReplay()` 로 토큰을 올리고 `afterChange({keepReplay:true})` 로 1단계부터 `stepMs = reduce ? 40 : dur + 140` 간격으로 목표 단계까지 채운다. `afterChange` 는 `keepReplay` 가 없으면 `cancelReplay()` 하므로 일반 조작이 리플레이를 즉시 취소한다.
7. **시나리오 데이터 → 두 갈래 렌더**:
   - 스테이지: `pageHtml(key)` · `stepsHtml()` · `cardBodyHtml()` · `indicatorHtml()`.
   - export: `exportReact()` 의 `SW_STEPS`(label·desc·title·text·rows) · `SW_ERROR/SW_WARNING` · `Stepper`/`DemoStepper` ; `exportTailwind()` 의 `STEPS`(label·desc·title·text) + 유틸리티 클래스 상수.
   - 시나리오를 추가하면 `SCENARIOS`(app·nav·kicker·title·sub·error·warning·prefLayout·steps) · `SCEN_ORDER` · `ICON_PATHS` 아이콘을 함께 추가.
8. **상태 스키마 (`S`, `cleanState()` 참고)**
```js
{
  scenario: 'checkout' | 'onboarding' | 'saas' | 'approval' | 'travel' | 'korean',
  layout: 'top' | 'compact' | 'vertical' | 'segmented',   // 시나리오 prefLayout 이 기본
  step: 0..steps.length-1,                                 // 기본 1 (두 번째 단계)
  status: 'none' | 'warning' | 'error',                    // 현재 단계에만 적용
  marker: 'check' | 'number' | 'dot',
  look: 0..5,                                              // 0 Stripe Clean … 5 Editorial Paper
  motion: 'fill' | 'spring' | 'snap',
  size: 'sm' | 'md' | 'lg',                                // 마커 24 / 30 / 36
  radius: 0..999,                                          // 룩 sigRadius 로 함께 잡힘
  accent: '#rrggbb',
  lockFuture: boolean,                                     // 이후 단계 잠금
  reduce: boolean                                          // prefers-reduced-motion 시뮬레이션
}
```
- `localStorage`: `sws.state.v1`(상태) · `sws.presets.v1`(프리셋, 최대 12개) · `sws.theme.v1`(스튜디오 테마).
- `applyScenario(key)` 는 `layout = SC.prefLayout`, `step = min(1, n-1)`, `status='none'` 으로 리셋한다.
9. **다운로드 파일명**: `stepper.css` / `stepper.tailwind.tsx` / `Stepper.tsx` (`DL_NAME`).
10. **키보드**: 전역 keydown 에서 INPUT/TEXTAREA/SELECT/contenteditable 은 무시. `←/→/Home/End`(preventDefault), `T`, `R`, `C`, `1–6`. `e.metaKey||ctrlKey||altKey` 는 무시.

## 스테이지 크롬(셸 CSS, 토큰 사용)
- `.swg-page`(absolute inset 0, column flex) · `.swg-top`(46px 앱 바) · `.swg-body`(flex:1, 세로 스크롤 허용, 가로 hidden) · `.swg-inner`(max-width 760, padding 22 28) · `.swg-kicker/h1/sub` — 모두 `var(--sw-*)` 로 칠해 룩 변경이 페이지까지 따라온다.
- 1600×1028 기본 상태에서 `.swg-body` 는 스크롤 없이 맞고, 좌·우 레일도 974px 에 정확히 들어간다(레일 내용을 늘리면 1028 높이에서 잘리므로 주의).
- ≤760px: `.stage{height:70vh;min-height:520px}`, `.spec` 2열, `.swg-inner` padding 축소. 세로 레이아웃은 640px 이하에서 1열로 쌓여 스테이지 내부 세로 스크롤로 동작한다(문서 가로 오버플로 0).

## 다음 확장 아이디어
- 단계별 검증(현재 단계 필수값 미입력 시 Continue 비활성 + 오류 상태 자동 전환)과 "이전 단계 수정 후 다시 오기" 하이라이트
- 서브스텝 / 중첩 위저드(단계 안 진행률), 모바일 하단 고정 Prev/Next 바 레이아웃
- 진행률 % 표시(세그먼트 바 위 수치), 룩별 아이콘 세트, 프리셋 JSON 가져오기/내보내기
- Tailwind export 를 CSS export 와 동등한 상태(data-state/data-status/data-locked) 변형까지 확장
