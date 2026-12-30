# CLAUDE.md — File Dropzone Studio (Day 29)

이 문서는 Claude Code에서 이 앱을 이어서 확장할 때를 위한 구조·규약·다음 아이디어 메모입니다.

## 한눈에 보기
- **단일 파일** `index.html` 하나로 동작합니다 (외부 빌드·CDN·네트워크 요청 0).
- 구성: `[앱 셸 CSS]` + `[스테이지 크롬·레이아웃 타일 CSS]` + `[HTML 골격]` + `<script>`(데이터 → 토큰 → `buildDropzoneCSS()` → export 3종 → 상태/큐/렌더/이벤트 → `window.__dz` 테스트 훅).
- Inter·JetBrains Mono는 woff2 서브셋을 base64로 심어 `@font-face`로 주입합니다(`INTER_B64`, `JB_B64` → `injectFonts()`).
- 테스트·스크린샷은 Playwright Chromium (`file://`로 열어 검증). 검증 스크립트는 워크스페이스 `.tmp/day29/verify.py`(129 체크), `finalshot.py`, `gallery.py`, `smoke.py` 참고.
- 소스 빌드: `.tmp/day29/part1.html`(헤드·CSS·body) + `app_a.js` + `app_b.js` + `app_c.js` 를 `build.py` 가 합쳐 `index.html` 생성(폰트 base64 치환 `__INTER__`/`__JB__`).

## 핵심 불변식 (깨면 안 되는 것)
1. **단일 출처 CSS**: `buildDropzoneCSS(S, live)` 하나가 세 곳을 만든다.
   - `live = true` → `#dzStage` 스코프로 `<style id="liveDzCss">`에 주입(스테이지 라이브 CSS). `#dzStage` 안의 가짜 페이지(`.dpg-*`)도 같은 토큰을 상속받는다.
   - `live = false` → CSS 탭 내용.
   - React export의 `DROPZONE_CSS` 템플릿 리터럴 = `safeTpl(buildDropzoneCSS(S, false))` → **CSS 탭과 바이트 단위 동일**.
   - 헤더 주석 문구는 live/export 가 **같아야** 한다(de-scope 비교). 모든 주석은 `/* … */` 로 닫는다.
   - 라이브 CSS와 export CSS 차이는 ① `#dzStage ` 스코프 접두사(`:root` 대신 `#dzStage`) ② 맨 끝 `#dzStage[data-reduced="1"] …{transition:none;animation:none}` 1줄뿐이어야 한다.
   - `@keyframes dz-in` / `dz-pop` 은 스코프하지 않는다(live/export 동일 문자열).
   - 새 스타일은 반드시 `buildDropzoneCSS()` 안에만 추가하고, 앱 셸 CSS(part1.html)의 클래스와 겹치지 않게 한다(`.dz-*` 는 빌더 전용, `.dpg-*` 는 가짜 페이지 전용, 셸은 `.scn/.lay/.look/.mot/.spec/.feed/...`).
   - CSS에는 백틱·`${`·`</script>`를 넣지 않는다.
2. **토큰은 `--dz-*` 접두사**: `tokensFor(S)`가 룩·강조색·사이즈·모션·radius에서 모든 토큰을 계산한다.
   - `--dz-font / --dz-font-head / --dz-mono / --dz-fw` · `--dz-canvas / --dz-canvas-grad / --dz-surface / --dz-surface2 / --dz-ink / --dz-ink2 / --dz-muted / --dz-line / --dz-line-strong` · `--dz-accent / --dz-accent-ink / --dz-accent-soft` · `--dz-good|warn|bad` 와 `-soft`·`-ink` · `--dz-border-w / --dz-radius / --dz-shadow / --dz-surface-blur`
   - `--dz-title-fs / --dz-hint-fs / --dz-name-fs / --dz-pad / --dz-icon / --dz-thumb / --dz-item-pad` = SM(16/12.5/26/32) · MD(24/14/32/38) · LG(32/16/38/44)
   - `--dz-dur / --dz-ease / --dz-pop` (모션 3종: smooth 280ms `cubic-bezier(.22,.61,.36,1)` · spring 380ms `cubic-bezier(.34,1.36,.64,1)` · snap 0ms `linear`)
   - **radius 0–999**: 드롭존은 `border-radius: var(--dz-radius)` 그대로, 큐 행·썸네일은 `min(var(--dz-radius), 12px/9px)`, Browse 버튼은 `min(var(--dz-radius), 999px)`. 기본 Stripe Clean r12 · Linear r10 · Vercel r8 · Soft Tint r16 · Neo-Brutal r4 · Editorial r6.
   - **점선 보더 색**은 `--dz-line-strong`(룩별 별도 토큰, `L.lineStrong`) — `line` 은 Linear/Soft 에서 너무 흐려 점선이 안 보임.
   - 룩별 강조 규칙(Linear 업로드 중 행 보더, Neo-Brutal Browse 하드 섀도)은 빌더 끝의 `if (L.key === …)` 블록에서 규칙으로 추가한다.
3. **레이아웃 4종은 `.dz-root[data-layout]` 로만 갈린다**:
   - DOM 공통 구조: `.dz-root[data-layout][data-view][data-state] > .dz-drop(role=button, tabindex=0, data-drag) > (.dz-ic | .dz-avatar) + .dz-copy(.dz-title > u + .dz-hint) + .dz-browse + .dz-over`, 그 아래 `.dz-list(role=list, aria-live=polite) > .dz-item(role=listitem, data-id, data-status, data-kind) > .dz-thumb(> i.dz-ext) + .dz-meta(.dz-name + .dz-sub + .dz-bar > i) + .dz-end(.dz-pct + .dz-stic + button.dz-retry + button.dz-x)`.
   - **dashed** (base): column 가운데 정렬 · `min-height: calc(var(--dz-pad) * 4.2)`.
   - **compact**: `.dz-drop{flex-direction:row; text-align:left}` · 아이콘 축소 · `.dz-copy{flex:1}` · `.dz-browse{margin-left:auto}`.
   - **split**: `.dz-root{display:grid;grid-template-columns:minmax(0,.92fr) minmax(0,1.08fr)}` · `.dz-list` 는 `surface2` 패널(보더·radius·padding 8) · ≤640px 미디어쿼리에서 1열.
   - **minimal**: 보더/배경/그림자 제거, `.dz-ic`·`.dz-browse` `display:none`, 제목 `font-weight:500` + `u` 강조 밑줄. dragover/error 규칙은 minimal 블록 **뒤에** 다시 선언(같은 명시도에서 순서로 이김).
4. **뷰(list/grid)**: `.dz-root[data-view="grid"]` — 갤러리 시나리오. `.dz-list` 가 `repeat(auto-fill, minmax(132px, 1fr))` 그리드, `.dz-item` column 카드, `.dz-thumb` 가 `aspect-ratio:4/3` 로 커지고 인라인 `style="background:<gradient>"`(시드) 또는 `url(blob:…)`(로컬 이미지)을 덮어씀, 오류 `.dz-sub` 는 2줄 클램프.
5. **상태 5종은 `S.state` + `.dz-root[data-state]`**:
   - `idle` → 시드 큐 그대로(혼합 상태) · `dragover` → 드롭존 강조 + `.dz-over{display:flex}` + 아이콘 반전 · `uploading` → 전부 uploading(시나리오 `prog` 64/38/22…) · `complete` → 전부 done 100 · `error` → 0번 파일 `errSize`(size) · 1번 파일 `errExt`(ext) · 나머지 done.
   - `buildQueue(S)` 가 `S.state`·`SC.files` 에서 결정적 큐를 만든다. id는 `q1..qn` 고정 — export(`DROPZONE_CSS`/`DZ_FILES`)가 매 호출 같은 문자열이어야 복사·다운로드 비교가 성립한다(랜덤/증가 id 금지).
   - 실제 런타임 큐는 `QUEUE`(전역) 배열이며 `updateList()` 가 같은 id·개수일 때 **innerHTML 교체 없이** 진행 바·%·sub·status 아이콘만 갱신한다(진행 애니메이션 유지). 구조가 바뀌면 `.dz-list` 만 다시 칠한다.
6. **업로드 애니메이션**:
   - `cancelSim()` 이 `simToken++` + `clearTimeout(simTimer)` — 모든 시뮬레이션(Simulate/Retry/실제 파일)은 하나의 `simTimer`/`simToken` 을 공유한다.
   - `runUploadAnimation(items)`: 70ms 틱, 각 항목 증가량 `100 / (8 + i*2)` (앞 파일이 먼저 끝남). `S.reduce` 면 즉시 100% 스냅. 끝나면 `settleStateAfterUpload()` 가 큐에서 상태를 재계산(error 있으면 error, 전부 done 이면 complete).
   - `simulateUpload()`: `S.state='uploading'`, `QUEUE = SC.files → uploading 0%`, `afterChange({keepSim:true})`, 애니메이션 시작.
   - `triggerError()` / `clearQueue()` / `retryItem(id)` / `removeItem(id)` / `addRealFiles(fileList)` / `openPicker()`.
   - 실제 파일은 `addRealFiles()` 에서 옵션으로 검증: `S.extFilter && !SC.extList.includes(ext)` → ext 오류, `S.maxSize && size > SC.maxMB*1024*1024` → size 오류. 이미지면 `URL.createObjectURL` 로 `g` 지정(메모리 내 미리보기, 전송 없음). `QUEUE = 새 항목 + 기존`.
7. **시나리오 데이터 → 두 갈래 렌더**:
   - 스테이지: `pageHtml()` · `dropHtml()` · `listHtml()` · `itemHtml()` · `hintText(S)` · `subText(it)`.
   - export: `exportReact()` 의 `DZ_FILES`(reactFiles(S) → buildQueue 기준) · `DZ_HINT/TITLE_PRE/TITLE_LINK/BROWSE/OVER/AVATAR/MULTI/ACCEPT` + `Dropzone`/`DemoDropzone` ; `exportTailwind()` 의 `FILES` + 유틸리티 클래스 상수.
   - 시나리오 필드: `name · tile · icon · chip · prefLayout · view · avatar? · avatarInitial? · ko? · app · nav · kicker · title · sub · dropTitlePre · dropLink · browseLabel · dropOver · acceptLabel · extList · maxMB · maxFiles · doneLabel? · errSize · errExt · files[name,size,kind,ext,status,progress?,errKind?,err?,g?,note?] · prog[]`.
   - `ko:true` 인 시나리오는 힌트·완료 라벨·오류 문구(“10 MB를 초과했어요 …”)가 한국어로 조립된다.
8. **상태 스키마 (`S`, `cleanState()` 참고)**
```js
{
  scenario: 'document' | 'gallery' | 'avatar' | 'csv' | 'media' | 'korean',
  layout: 'dashed' | 'compact' | 'split' | 'minimal',   // 시나리오 prefLayout 이 기본
  state: 'idle' | 'dragover' | 'uploading' | 'complete' | 'error',
  look: 0..5,                                            // 0 Stripe Clean … 5 Editorial Paper
  motion: 'smooth' | 'spring' | 'snap',
  size: 'sm' | 'md' | 'lg',
  radius: 0..999,                                        // 룩 sigRadius 로 함께 잡힘
  accent: '#rrggbb',
  multi: boolean, maxSize: boolean, extFilter: boolean,  // 옵션 토글(기본 true)
  reduce: boolean                                        // prefers-reduced-motion 시뮬레이션
}
```
- `localStorage`: `dzs.state.v1`(상태) · `dzs.presets.v1`(프리셋, 최대 12개) · `dzs.theme.v1`(스튜디오 테마).
- `applyScenario(key)` 는 `layout = SC.prefLayout`, `state='idle'`, `QUEUE=buildQueue(S)` 로 리셋한다.
- `applyLook(i)` 는 `accent = L.accent`, `radius = L.sigRadius` 를 함께 잡는다.
9. **다운로드 파일명**: `dropzone.css` / `dropzone.tailwind.tsx` / `Dropzone.tsx` (`DL_NAME`).
10. **키보드**: 전역 keydown 에서 INPUT/TEXTAREA/SELECT/contenteditable 은 무시. `T`, `R`(simulateUpload), `C`, `1–6`. `e.metaKey||ctrlKey||altKey` 는 무시. 드롭존 포커스에서 `Enter`/`Space` → `openPicker()`.
11. **테스트 훅 `window.__dz`**: `state`, `patch(p)`, `defaultState()`, `applyScenario/applyLayout/setState/applyLook/setMotion/setSize/setRadius/setAccent/setReduce/setOption`, `simulateUpload/triggerError/clearQueue/retryItem/removeItem/addRealFiles/openPicker`, `queue()`, `css()/liveCss()/liveCssText()/code(kind)/toggleTab(k)`, `savePreset/applySavedPreset/deleteSavedPreset/presets()`, `feed()`, `setTheme/toggleTheme`.
    - Playwright에서 체크박스 토글은 `label.tog` 를 클릭(`input` 은 시각적으로 숨김·`pointer-events:none`).
    - flex 자식의 computed `display` 는 blockified(`inline-flex`→`flex`) — 테스트는 `in ('flex','inline-flex')` 로 확인.
    - `transitionDuration` 처럼 여러 값이면 `'0s, 0s, 0s, 0s'` 로 나온다 — split 해서 전부 0s 인지 확인.

## 스테이지 크롬(셸 CSS, 토큰 사용)
- `.dpg-page`(absolute inset 0, column flex) · `.dpg-top`(46px 앱 바) · `.dpg-body`(flex:1, 세로 스크롤 허용, 가로 hidden) · `.dpg-inner`(max-width 780, padding 22 28) · `.dpg-kicker/h1/sub` — 모두 `var(--dz-*)` 로 칠해 룩 변경이 페이지까지 따라온다.
- 1600×1028 기본 상태에서 `.dpg-body` 는 스크롤 없이 맞고, 좌·우 레일도 974px 에 정확히 들어간다(레일 내용을 늘리면 1028 높이에서 잘리므로 주의).
- ≤760px: `.stage{height:70vh;min-height:520px}`, `.spec` 2열, `.dpg-inner` padding 축소.
- 실측 스펙(`specDrop`)은 `#dzRoot .dz-drop` 의 `offsetWidth × offsetHeight` — `updateSpec()` 이 `syncControls()` 안에서도 불리고, `ResizeObserver(dzStage)` 가 60ms 디바운스로 갱신한다.

## 다음 확장 아이디어
- 업로드 큐 정렬·필터(상태별 칩), 전체 일괄 재시도/모두 지우기 확인 단계
- 청크 업로드/일시정지 시뮬레이션, 파일별 썸네일 EXIF·해상도 표시(로컬 `Image` 디코드)
- `paste` 이벤트로 클립보드 이미지 붙여넣기 업로드, 폴더 드롭(`webkitGetAsEntry`) 안내
- Tailwind export 를 CSS export 와 동등한 상태(`data-state`/`data-status`/`data-drag`) 변형까지 확장
- 프리셋 JSON 가져오기/내보내기, 시나리오별 커스텀 파일 편집 UI
