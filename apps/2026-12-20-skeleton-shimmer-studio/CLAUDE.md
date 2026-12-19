# CLAUDE.md — Skeleton & Shimmer Studio

Claude Code로 이어서 확장할 때의 구조 안내입니다. 빌드 도구는 없고 `index.html` 한 파일입니다.

## 파일 구조

```
index.html
├── <style>        디자인 토큰(:root / [data-theme="dark"]) · 3열 셸 · 좌측 레일(Layout·Blocks·Motion·Surface·Summary) · 중앙 Stage(헤더 토글·fit·하단 힌트) · 우측 레일(Looks·My Presets·Export) · 라이브 스켈레톤 CSS · Loaded 카드 CSS · 반응형
├── <body>         상단바 / 좌: Layout(Tile 6) · Blocks(탭+슬라이더) · Motion · Surface&Color · Summary / 중앙: Stage(loadSeg·Replay·fitBox·rmBadge) / 우: Looks(6) · My Presets · Export
└── <script>       한 개의 실행 블록 (아래 섹션 번호대로 이어짐)
    ├─ 1     Basics — $, clamp, hex/luminance, toast, copyText, downloadFile
    ├─ 2     LAYOUTS 6종 · FM/FIELDS(필드 스펙) · SURFACES 5 · LOOKS 6 · surfaceOf(base)
    ├─ 3     buildLayoutTree — 레이아웃별 el/bone 트리 빌더 + toHTML / toJsx / twClasses 직렬화
    ├─ 4     loadedHTMLFor — 레이아웃별 실제 콘텐츠 카드(인라인 SVG 일러스트 포함)
    ├─ 5     cssVarsBlock / skCssCore / exportCSS / twBoneBase / exportTailwind / exportReact
    ├─ 6     cleanState / serialState · S · uiLoaded · uiCode · LAST_FIT
    ├─ 7     fitStage / renderStage / countBones / updateSummary · setLoaded / replayLoading
    ├─ 8     TPL_ICON · buildLayoutGrid / buildSurfaceGrid / buildLookGrid · renderInspector · reflect
    ├─ 9     Actions — setLayout / selectBlock / setMotion / applyLook / applySurface / resetBlocks · 프리셋 · copyCode / downloadCode · saveSoon · toggleTheme
    ├─ 10    wire() — 이벤트 · 단축키 · ResizeObserver
    └─ 11    init() · window.__sks 테스트 훅
```

## 파이프라인 (단일 출처)

```
S (state: layout, motion, speed, angle, hiWidth, reduced, base, hi, block, bp)
  └─ buildLayoutTree(S, surfaceOf(S.base)) ──▶ 노드 트리 { t:'el'|'bone', style, children, block }
        ├─ toHTML(tree, preview=true)   → #pvRoot 스켈레톤 (data-block으로 블록 선택)
        ├─ toJsx(tree, 'react')         → React TSX <Bone style={{…}} />
        └─ toJsx(tree, 'tw')            → Tailwind JSX (className + BONE 상수)
  └─ skCssCore(S) + cssVarsBlock(S)     → CSS 탭 · React SKELETON_CSS · Tailwind BONE 클래스
```

- **모든 스타일은 트리 노드의 인라인 style 객체**에 들어 있습니다. 레이아웃 CSS 클래스에 기대지 않으므로 같은 트리에서 HTML(preview) · React style object · Tailwind 임의값 유틸리티가 그대로 나옵니다.
- `bone(block, style)`의 `block`이 비어 있으면(`''`) 클릭 선택 대상이 아닌 장식용 뼈대입니다(KPI 축 눈금, 피드 메타 점 등).
- 애니메이션 CSS는 미리보기(`.sk-scope[data-motion="shimmer"] .sk-bone`)와 내보내기(`skCssCore`)가 같은 규칙을 씁니다: `background-size:300% 100%`, `background-position:150% 0 → -150% 0`, 그라데이션 각도 `90 + angle`, 스톱 `50 ± hiWidth/2`.
- Loaded 모드는 `loadedHTMLFor(S)`가 만드는 별도 HTML(인라인 SVG 일러스트 + `--ld-*` 변수)입니다. 블록 파라미터와 무관하게 최종 콘텐츠를 보여 주며, 서피스 배경/잉크는 `surfaceOf(base)`에서 나옵니다.

## 주요 함수 / 상수

| 함수 / 상수 | 역할 |
| --- | --- |
| `LAYOUTS` | 6개 프리셋: 이름·폭(390/540/640)·블록 목록·기본 `bp`·힌트. 새 레이아웃은 여기 + 빌더 + 로더 + `TPL_ICON` + `COMP_NAME` |
| `FM` / `FIELDS` | 필드 메타(단위·범위)와 레이아웃×블록별 표시 필드/라벨 (`getFieldSpec`, `fieldsOf`) |
| `SURFACES` / `LOOKS` | 서피스 5종(라이트/다크/라벤더/웜/슬레이트)과 룩 6종(모션+컬러 묶음) |
| `surfaceOf(base)` | `relLum(base) < 0.32`면 다크 서피스. Loaded 카드·트리 루트 배경·차트 색 파생 |
| `buildRouteTree … buildSplitTree` | 레이아웃별 `el/bone` 트리. 블록 파라미터(너비 % · 줄 수 · 반경 · 간격)를 여기서 소비 |
| `toHTML / toJsx / twClasses` | 동일 트리의 3가지 직렬화. `twClasses`가 인라인 style → Tailwind 임의값 변환 |
| `skCssCore / exportCSS / exportTailwind / exportReact` | 내보내기. `hwStops()`로 하이라이트 스톱 %, `animLabel()`으로 요약 문구 |
| `cleanState(raw)` | localStorage·프리셋·`setState`의 관문. 레이아웃별 필드 범위로 클램프, HEX 검증 |
| `fitStage()` | `#pvRoot`의 비스케일 크기를 재서 `scale()`(데스크톱 최대 1.25, 모바일 1)과 `#fitBox` 크기 설정 |
| `renderStage(swap)` | 스켈레톤/로드드 innerHTML, `--sk-*` 변수, `.rm`, `.sel`, `#stageMeta`, `#animMeta`, Summary 갱신 |
| `renderInspector()` | 블록 탭(`.btab`) + 필드 슬라이더(`#bf_<key>`) 재생성. 슬라이더 입력 중에는 재생성하지 않음 |
| `reflect()` | 모든 컨트롤 상태(타일·세그·슬라이더·컬러·서피스·룩·코드 탭·코드 박스) 동기화 |
| `applyLook / applySurface / applyPreset` | Look은 모션·컬러만, 프리셋은 전체 상태 복원 |
| `window.__sks` | 테스트 훅: `state, DEF, LAYOUTS, LOOKS, SURFACES, setState, setLayout, selectBlock, setLoaded, replayLoading, applyLook, code(kind), tree, skeletonHTML, loadedHTML, fit, presets, savePreset, applyPreset, deletePreset, toggleTheme, copyCode, downloadCode` |

## 상태 모델

- 키: `localStorage['sks.state.v1']`(120ms 디바운스 `saveSoon` + `pagehide`), 프리셋 `sks.presets.v1`(최대 12), 테마 `sks.theme.v1`(`<head>` 인라인 스크립트로 첫 페인트 전에 복원).
- `layout, motion, speed, angle, hiWidth, reduced, base, hi, block, bp` 저장. `uiLoaded`, `uiCode`는 UI 전용이라 저장하지 않습니다.
- 레이아웃을 바꾸면 `bp`가 그 레이아웃의 기본값으로 초기화되고 `block`은 첫 블록이 됩니다. 프리셋 적용은 저장된 `bp`·`block`까지 복원합니다.

## 주의

- **트리와 DOM 뼈대 수 일치**: `renderStage`는 `toHTML(buildLayoutTree(...))`만 사용합니다. 미리보기용 별도 마크업을 만들지 마세요.
- **트리 루트 폭**: 각 빌더 루트의 `width`(390/540/640px)가 `#pvRoot.offsetWidth`가 되어 `fitStage` 스케일 기준이 됩니다. 트리에 `width:100%`를 쓰면 fit이 무너집니다.
- **애니메이션 재시작**: `renderStage`가 innerHTML을 다시 그리면 스켈레톤 애니메이션이 처음부터 시작됩니다. 슬라이더 `input`마다 `renderStage(false)`가 불리므로 잦은 드래그에서 깜빡임이 보이면 스타일만 갱신하는 경로를 추가하세요.
- **reduce 미디어쿼리와 시뮬레이션**: 앱 CSS 말미의 `@media (prefers-reduced-motion: reduce)`는 OS 설정용, `.sk-scope.rm`은 시뮬레이션 토글용입니다. 내보내기 코드에는 OS용 미디어쿼리가 항상 포함됩니다.
- **Tailwind 임의값**: `twClasses`는 공백을 `_`로 바꿉니다(`p-[12px_12px_0_12px]`, `grid-cols-[46%_minmax(0,1fr)]`). 쉼표가 있는 `rgba(...)`·`linear-gradient(...)`는 그대로 넣습니다.
- **Tailwind `border-b`**: `borderBottom:'1px solid rgba(...)'`는 `border-b border-b-[rgba(...)]`로 변환됩니다. 전 테두리는 `border-[4px] border-[#hex] box-border`.
- **React TSX**: `SKELETON_CSS`는 템플릿 문자열 안에 `:root/.sk-bone/@keyframes/@media`를 담고 `SkeletonStyles`가 `<style>`로 주입합니다. `Bone`은 className `sk-bone` + 인라인 style.
- **접근성/포커스**: 숨긴 체크박스(`#chkReduced`)는 `.switch-row` 라벨 클릭으로 토글됩니다. Space 단축키는 text 입력/체크박스가 아닐 때 전역으로 Skeleton↔Loaded를 전환합니다.
- **Playwright**: 클립보드 검증은 `context.grant_permissions(['clipboard-read','clipboard-write'])` 후 `navigator.clipboard.readText()`. 다운로드는 `page.expect_download()`. 스크린샷 대표 상태는 Split Detail + Iris Glow 룩 + Title 블록 선택이며, 쉬머 하이라이트를 고정하려고 `.sk-bone`의 `animation:none; background-position:48% 0`을 인라인으로 준 뒤 촬영했습니다.
- **레이아웃**: 1600px 3열(304 / 가변 / 356)에서 좌우 레일 내부 스크롤 0. ≤1180px 세로 흐름(스테이지 62vh → 레일 2열), ≤760px 1열 + 스테이지 높이 자동.

## 다음 확장 아이디어

- **레이아웃 추가**: `buildListCardTree` 등 빌더 하나 + `LAYOUTS` 항목 + `loadedHTMLFor` 로더 + `TPL_ICON`/`COMP_NAME` 한 줄이면 타일·키(`1–6`→`1–7`)·블록 인스펙터·3종 내보내기가 자동으로 따라옵니다.
- **블록 추가**: 예: `Badge`·`Tabs`·`Progress` — `FIELDS`에 필드 스펙을 넣고 빌더에서 `bone('badge', …)`를 쓰면 됩니다.
- **타임라인/프리뷰 재생**: `Replay`를 `setTimeout` 1단계 대신 실제 컨텐츠 지연(크로스페이드·스태거)로 확장하면 로딩 시퀀스 데모가 됩니다.
- **내보내기 확장**: Vue SFC · Svelte · HTML+CSS 한 파일 ZIP, `--sk-*` 이름 접두사 옵션, 다크 모드용 `prefers-color-scheme` 변수 세트.
- **접근성 힌트 생성**: 스켈레톤에 `aria-hidden="true"` + `role="status"` 래퍼·`aria-busy`를 포함한 HTML/TSX 옵션 토글.
- **공유**: 상태 URL 해시 퍼머링크(현재 상태를 base64로), PNG 미리보기 내보내기.
