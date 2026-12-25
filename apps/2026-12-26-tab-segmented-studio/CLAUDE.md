# CLAUDE.md — Tab & Segmented Control Studio (Day 24)

이 문서는 Claude Code에서 이 앱을 이어서 확장할 때를 위한 구조·규약·다음 아이디어 메모입니다.

## 한눈에 보기
- **단일 파일** `index.html` 하나로 동작합니다 (외부 빌드·CDN·네트워크 요청 0).
- 구성: `[앱 셸 CSS]` + `[스테이지 크롬 CSS]` + `[HTML 골격]` + `<script>`(데이터 → 토큰 → `buildTabCSS()` → export 3종 → 상태/렌더/이벤트 → `window.__ts` 테스트 훅).
- Inter·JetBrains Mono는 woff2 서브셋을 base64로 심어 `@font-face`로 주입합니다(`INTER_B64`, `JB_B64` → `injectFonts()`).
- 테스트·스크린샷은 Playwright Chromium (`file://`로 열어 검증). 검증 스크립트는 워크스페이스 `.tmp/day24/verify.py`, `finalshot.py` 참고.

## 핵심 불변식 (깨면 안 되는 것)
1. **단일 출처 CSS**: `buildTabCSS(S, live)` 하나가 세 곳을 만든다.
   - `live = true` → `#tsStage` 스코프로 `<style id="liveTabCss">`에 주입(스테이지 라이브 CSS)
   - `live = false` → CSS 탭 내용
   - React export의 `TAB_CSS` 템플릿 리터럴 = `safeTpl(buildTabCSS(S, false))` → **CSS 탭과 바이트 단위 동일**
   - 새 스타일은 반드시 `buildTabCSS()` 안에만 추가하고, 앱 셸 CSS(`part1.html`의 스테이지 크롬)와 클래스가 겹치지 않게 한다.
   - 라이브 CSS와 export CSS 차이는 ① 스코프 접두사(`#tsStage `, `:root` 대신 `#tsStage`) ② 끝에 붙는 reduced-motion 시뮬레이션 2줄뿐이어야 한다(`norm_css()`로 비교).
   - CSS에는 백틱·`${`·`</script>`를 넣지 않는다(템플릿 리터럴 안전성).
2. **인디케이터 좌표는 실측**: `.ts-ind`는 `--ts-ix`(리스트 패딩 박스 기준 left) · `--ts-iw`(폭)만 JS가 세팅한다.
   - `measureTab(tab) = tabRect.left - listRect.left - list.clientLeft`, `tabRect.width`.
   - `#tsTabs[data-ready="0"] .ts-ind{transition:none}` → 첫 배치·리빌드·리플레이는 ready=0으로 순간이동, rAF에서 ready=1 후 목표 위치로 슬라이드.
   - `ResizeObserver(tsList)` + `window.resize` + `document.fonts.ready`에서 `positionIndicator()` 재실행.
3. **인디케이터 기하 규칙** (`buildTabCSS` 안):
   - `pill`: `top: var(--ts-pad); height: calc(100% - pad*2); border-radius: var(--ts-pill-r)`
   - `underline`: `top:auto; bottom:0; height: var(--ts-bar-h); background: var(--ts-accent)` (top:auto 필수!)
   - `top`: `top:0; bottom:auto; height: var(--ts-bar-h)`
   - `outline`: `top: calc(pad - 2px); height: calc(100% - pad*2 + 4px); border: var(--ts-ring-w) solid accent; box-shadow: 0 0 0 3px accent-soft`
   - 라인 인디케이터(`underline`/`top`)는 컨테이너가 `padding:0; gap:16~24px; background:transparent; border-bottom:1px solid line; border-radius:0`.
4. **ARIA/키보드**: 탭은 `role="tab"`, `aria-selected`, roving `tabindex`, `aria-controls="tabPanel"`; 패널은 `role="tabpanel"`, `aria-labelledby="ts-tab-N"`, `tabindex="0"`. 키보드는 자동 활성화(포커스=선택), `nextEnabled()`/`edgeEnabled()`가 비활성 탭을 건너뛴다.
5. **룩-인디케이터 연결**: `applyLook(i)`는 해당 룩의 대표 인디케이터(`LOOKS[i].sig`)와 대표 강조색으로 함께 전환한다. 프리셋 적용·`setState()`는 저장된 값을 그대로 복원한다.
6. **대비 잉크**: `contrastInk(hex)`는 상대휘도 > 0.28이면 `#111111`, 아니면 `#ffffff`. Neo-Brutal의 `#ff5941` 알약 위 글자가 어두워지고 `#6366f1`은 흰 글자가 된다.

## 상태 스키마 (`S`, `cleanState()` 참고)
```js
{
  scenario: 'billing' | 'settings' | 'analytics' | 'editor' | 'inbox' | 'korean',
  look: 0..5,                 // LOOKS 인덱스
  indicator: 'pill' | 'underline' | 'top' | 'outline',
  motion: 'spring' | 'smooth' | 'snap',
  size: 'sm' | 'md' | 'lg',
  radius: 0..999,             // 999 = pill
  accent: '#rrggbb',
  fullWidth: bool, showIcons: bool, showBadges: bool, showDisabled: bool,
  reduce: bool,               // prefers-reduced-motion 시뮬레이션
  active: 0..n-1              // 현재 탭 인덱스 (비활성 탭이면 첫 활성 탭으로 보정)
}
```
저장 키: `tss.state.v1`, `tss.presets.v1`(최대 12개), `tss.theme.v1`(light/dark).

## 코드 지도 (`<script>` 섹션)
| 섹션 | 내용 |
| --- | --- |
| 1. Basics | `$`, `esc`, `hexA`, `mixHex`, `lumOf`, `contrastInk`, `sq`(TSX 문자열 이스케이프), 클립보드/다운로드 |
| 2. Data | `ICON_PATHS`, `SIZES`, `INDICATORS`, `MOTIONS`, `LOOKS`(토큰, `@accent*` 플레이스홀더), `OPTS`, `SCENARIOS`, `ANALYTICS`, `MAIL_DATA`, `TASK_DATA` |
| 3. Engine | `tokensFor(S)` → `buildTabCSS(S, live)` |
| 4. Export | `exportItems(S)`, `exportTailwind(S)`, (part2b) `exportReact(S)`, `codeOf(kind)` |
| 5–6. State | `cleanState`, `loadPresets`, `savePresets` |
| 7–8. DOM/빌더 | 레일 그리드(`buildScenarioTiles`, `lookPreview`, `buildIndGrid`, `buildMotGrid`, `buildToggles`, `buildSwatches`) |
| 9. Stage | `visibleTabs`, `tabsMarkup`, `measureTab`, `positionIndicator`, `observeList`, `renderTabs`, `panelHtml`(시나리오별 패널 HTML), `renderHero`, `renderPanel` |
| 10. Curve | `curvePoints()`(베지어 샘플 → SVG path), `updateCurve`, `sweepCurve`(점 이동) |
| 11. Sync | `applyLiveCSS`, `applyStageTheme`, `syncControls`, `refreshCode` |
| 12. Actions | `applyScenario/Look`, `setIndicator/Motion/Size/Radius/Accent/Option/Reduce`, `setActive`, `nextTab`, `replayIndicator`, 프리셋 CRUD, `copyCode`, `downloadCode` |
| 13. Wiring | 모든 이벤트(레일 클릭, `#tabWrap` 클릭/키다운, 단축키 `1–6 R T C`) |
| 14. Init/Hook | `init()`, `window.__ts` — 검증용 API (`state`, `setState`, `css()`, `liveCss()`, `code(k)`, `measure()`, `setActive`, `replayIndicator`, `presets()`, `feed()` …) |

### DOM 골격 (스테이지)
```
#tsStage[data-look][data-reduced]
  .ts-scroll > .ts-inner
    .ts-card
      .ts-head (eyebrow / h1 / desc / chip)
      #tabWrap.tabwrap
        #tsTabs.ts-tabs[role=tablist][data-full][data-ready][data-ind][data-motion]
          #tsInd.ts-ind
          button.ts-tab[role=tab][aria-selected][tabindex] > .ts-ico? + .ts-lbl + .ts-badge?
      #tabPanel.tp.ts-panel[role=tabpanel][aria-labelledby][data-id]
    #specStrip.spec (실측 x·width·duration·easing)
```
스테이지 크롬(`.ts-card`, `.ts-head`, `.tp-*`, `.spec`)은 **룩 토큰 `--ts-*` 를 CSS 변수로 소비**한다. 그래서 룩을 바꾸면 패널·카드까지 같은 팔레트로 따라온다. 새 패널 클래스를 추가할 때는 고정 색 대신 `var(--ts-ink)`, `var(--ts-surface2)`, `var(--ts-accent)` 등을 쓴다.

## 실행·검증
```bash
# 브라우저에서 열기
open index.html

# 워크스페이스의 검증 재실행 (Playwright Chromium, file:// 로드)
LD_LIBRARY_PATH=/workspace/.tmp/sysroot/usr/lib/x86_64-linux-gnu TMPDIR=/workspace/.tmp python3 /workspace/.tmp/day24/verify.py
# 대표 스크린샷 재촬영 (1600×1028, DPR 2 → 3200×2056)
python3 /workspace/.tmp/day24/finalshot.py
```
- `verify.py`는 159개 체크(레이아웃, 단일 출처 CSS, ARIA/키보드, 인디케이터·모션·reduced, 시나리오·룩, 옵션, 내보내기·복사·다운로드, 프리셋·새로고침·테마, 폭 스윕)를 돕니다.
- 앱을 수정하면 반드시 ① 단일 출처 정규화 비교(B4) ② React `TAB_CSS` 비교(B14) ③ 인디케이터 실측(C2) ④ 1600 레일·스테이지 무스크롤(A12–A15) ⑤ 폭 스윕(L5)을 다시 확인하세요.

## 자주 하는 확장과 손대는 곳
- **시나리오 추가**: `SCENARIOS`에 `{name, tile, icon, chip, eyebrow, title, desc, aria, tabs[]}` 추가 → `SCEN_ORDER`에 키 추가 → `panelHtml()`에 `if (key === '...')` 분기(또는 데이터 테이블) 추가. 아이콘은 `ICON_PATHS`에 path 추가.
- **룩 추가**: `LOOKS`에 토큰 객체 추가(`sig` 대표 인디케이터, `@accent*` 플레이스홀더 사용 가능). `tokensFor()`에 룩 전용 파생(soft/stripe/b… 스타일)이 필요하면 `if (L.key === ...)` 블록 추가. 룩 카드 미리보기는 `lookPreview(i)`가 토큰에서 자동 생성.
- **인디케이터 추가**: `INDICATORS`/`IND_ORDER`에 항목 추가 → `buildTabCSS()`의 `if (ind === ...)`에 기하 규칙 추가 → 필요하면 `.ind-bar[data-k="..."]` 미리보기 CSS 추가 → `exportTailwind()`의 `indPos` 분기.
- **모션 추가**: `MOTIONS`에 `{name, hint, dur, ease, panel}` 추가(베지어 문자열만 맞추면 `curvePoints()`가 자동으로 곡선을 그림).
- **사이즈 추가**: `SIZES`에 `{h, fs, px, ic, ig, gapPill, gapLine, pad, bgH, bgFs, bgPx}` 추가 → `#segSize` 버튼 1개.
- **내보내기 템플릿**: `exportReact()`/`exportTailwind()`의 문자열 배열. TSX 안의 작은따옴표는 JS **큰따옴표** 문자열로 push하면 이스케이프 지옥을 피할 수 있다.

## 다음 확장 아이디어
1. **세로(vertical) 탭 / 좌측 내비게이션**: `orientation: 'horizontal' | 'vertical'`을 상태에 추가하고 인디케이터를 `translateY` 축으로 — `buildTabCSS()`의 전환 축만 분기하면 됨.
2. **스크롤 가능 탭 + 자동 스크롤**: 탭이 넘칠 때 활성 탭을 `scrollIntoView({inline:'nearest'})`로 노출, 양끝 페이드 마스크.
3. **닫기/추가 가능한 탭(브라우저 탭 스타일)**: `×` 버튼 + `+` 추가, 인디케이터 폭이 줄어드는 전환 미리보기.
4. **다중 인스턴스 비교**: 같은 설정을 2~3개 컨테이너 폭(320/480/768)에 동시에 렌더해 반응형 탭 줄바꿈/스크롤을 비교.
5. **URL 공유**: 상태를 해시(`#s=base64`)에 인코딩해 링크로 공유·되불러오기, 프리셋 JSON 내보내기/가져오기.
6. **커스텀 베지어 모션 에디터**: Motion Curve 카드의 곡선을 드래그해 `cubic-bezier()` 컨트롤 포인트를 직접 조정(스프링 물리 옵션 포함).
7. **패널 콘텐츠 일반화**: 시나리오 패널 HTML을 데이터 스키마(제목/설명/KPI/목록/차트)로 분리해 사용자 편집·내보내기까지 확장.
8. **접근성 감사 모드**: 대비 비율·포커스 링·터치 타깃(≥44px) 체크리스트를 스테이지 옆에 표시.
9. **코드 내보내기 포맷 추가**: Vue SFC, Svelte, Web Component, Headless UI 어댑터.
10. **탭 전환 진동/사운드 미세 피드백**(모바일), `View Transitions API` 데모 모드.
