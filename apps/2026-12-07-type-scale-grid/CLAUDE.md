# CLAUDE.md — Type Scale & Fluid Grid Studio 이어서 개발하기

Claude Code(또는 다른 편집자)가 이 앱을 이어서 키울 때 필요한 구조·계산식·확장 지점을 정리한 문서입니다.
앱은 **단일 `index.html`** 입니다. 빌드 도구도, 런타임 의존성도, 외부 요청도 없습니다.

```bash
cd apps/2026-12-07-type-scale-grid
python3 -m http.server 8000     # http://localhost:8000
# 또는 index.html 더블클릭 (file://에서도 동작)
```

---

## 1. 파일 구조

```
2026-12-07-type-scale-grid/
├── index.html   # 앱 전체 (CSS + 마크업 + JS, 약 200KB — Inter/JetBrains Mono latin 서브셋 base64 포함)
├── preview.png  # 대표 상태 스크린샷 (1600×1028 @2x)
├── README.md    # 사용자용 소개·계산식
└── CLAUDE.md    # 이 문서
```

### index.html 안의 순서

| 위치 | 내용 |
| --- | --- |
| 1–10행 | 메타, 파비콘(데이터 URI) |
| 11–647행 | `<style>`. `@font-face` 2종 → 디자인 토큰 `:root` / `[data-theme="dark"]` → 셸(상단바·3열 레일·스테이지·상태바) → 프리뷰 3모드 → 오버레이 → 우측 레일 → 반응형 |
| 649–885행 | 마크업. 상단바 / 좌측 컨트롤 4그룹 / 스테이지 / 우측 레일 3그룹(A·B·C) / 상태바 |
| 887–1724행 | `<script>` IIFE 하나 |

### JS 섹션 지도

```
STEPS, RATIOS, DEFAULTS     9단계 정의, 비율 프리셋, 기본 상태
load/loadPresets/save        localStorage (예외는 조용히 무시). 첫 방문이면 창 폭으로 뷰포트 선택
baseAt(vw)                   뷰포트별 기준 크기 (min→max 선형 보간)
sizeAt(n, vw)                baseAt(vw) × ratio^n
lhFor(n) / lsFor(n)          광학 행간·자간 (0.055 / 0.0075 계단)
gridFor(vw)                  실효 컬럼·거터·마진 (좁은 프레임에서 8→4컬럼, 마진 6% 상한)
baselineFor(vw)              b × leading(0)
clampCss(n, unit)            clamp() 문자열 생성 (px | rem)
buildRatios / buildTable     한 번만 만드는 DOM. 표 행은 재사용하며 값만 갱신
clampCss/twCode/jsonCode     내보내기 3종
highlight                     코드 syntax coloring (문자열은 전부 앱이 만든 것)
HTML_ED / HTML_UI / HTML_AR   프리뷰 3모드 템플릿 문자열
renderPreview                모드 클래스 + innerHTML 교체
applyTheme/applyVars         테마, 프리뷰 CSS 변수(--t-* / --lh-* / --ls-* / --g-*)
applyControls                상태 → 입력 필드 (포커스 중인 숫자 입력은 건드리지 않음)
paintTable/paintCode/paintPresets/paintCmp/paintStatus
layoutFrame                  프레임 폭·배율·래퍼 높이 계산 + 세로 중앙 정렬 + 베이스라인 정렬
alignBaseline                본문 첫 줄 위치를 재서 오버레이 오프셋 지정
update(opt)                  applyTheme → applyControls → applyVars → paint* → layoutFrame → save
bind                         모든 이벤트 (data-bind / data-switch / 세그먼트 / 프리셋 / 키보드 / ResizeObserver)
setMode/setViewport/cycleMode/savePreset/copyText/toast
window.__tsg                  검증용 핸들 (S, update, setMode, setViewport, presets())
```

## 2. 데이터 모델

`S` 하나가 전부입니다. (localStorage 키 `tsg.v1`, 프리셋은 `tsg.presets.v1`)

```js
S = {
  scale:  { base: 17, growth: 12, ratio: 1.25, fluid: true },
  view:   { min: 390, max: 1440 },
  rhythm: { leading: 1.5, tracking: 0.005, opticalLeading: true, opticalTracking: true },
  grid:   { cols: 12, gutter: 24, margin: 64 },
  ui:     { theme:'light', mode:'editorial', viewport:1440, grid:false, baseline:false, exp:'css' }
}
presets = [{ id, name?, example?, scale:{…}, rhythm:{…} }]
```

- `S.scale.base`는 **최소 뷰포트에서의 본문 크기**입니다. 최대 뷰포트 값은 `base × (1 + growth/100)`.
- 비율은 하나(`ratio`)로 고정되어 min/max 양 끝에 같이 적용됩니다. 끝값을 따로 두고 싶다면 3번 항목 참고.
- 프리셋은 `scale` + `rhythm`만 담습니다(뷰포트·그리드는 전역).

## 3. 렌더링 파이프라인

1. **상태 변경** — 입력 이벤트 → `S` 갱신 → `update()`
2. **변수 반영** — `applyVars()`가 `#scope`에 `--t-xs … --t-5xl`, `--lh-*`, `--ls-*`, `--g-cols/gutter/margin`, `--bl`을 인라인으로 씁니다. 프리뷰는 이 변수만 참조하므로 크기 변경은 DOM 재생성 없이 즉시 반영됩니다
3. **표** — 행 DOM은 고정, 값과 막대 폭만 갱신 (막대는 CSS transition으로 부드럽게)
4. **프레임** — `layoutFrame()`이 `width`(뷰포트 px) + `transform: scale()` + 래퍼 높이를 계산합니다. 프리뷰 내부는 **컨테이너 쿼리**(`.frame{container-type:inline-size}`)로 실제 반응합니다
5. **저장** — 220ms 디바운스로 localStorage

### 프리뷰 반응 규칙 (컨테이너 쿼리)

| 폭 | Editorial | Product UI | Article |
| --- | --- | --- | --- |
| ≥ 1000 | 12컬럼, 2단 본문, 메타 우측 | 사이드바 + 3카드 | 33em 단일 단 |
| 641–999 | 1단 본문, 메타 3열 | 사이드바 가로 배치 | 동일 |
| ≤ 640 | 1단, 상단 라벨 1개 | 사이드바 숨김, 카드 1열, 표 3열 | 동일 |

## 4. 계산식

```js
baseAt(vw)  = fluid ? b + (b·(1+g/100) − b) · clamp((vw−vmin)/(vmax−vmin),0,1) : b
sizeAt(n,vw)= baseAt(vw) · r^n
lhFor(n)    = opticalLeading ? clamp(L − 0.055n, 1.02, 1.90) : L
lsFor(n)    = opticalTracking? clamp(T − 0.0075n, −0.06, 0.12) : T
clampCss    : lo=b(vmin)·r^n, hi=b(vmax)·r^n
              slope=(hi−lo)/(vmax−vmin), intercept=lo−slope·vmin
              clamp(lo, intercept + slope·100 vw, hi)   ← rem이면 /16
```

`clampCss()`가 CSS·Tailwind·JSON 세 출력의 단일 출처입니다. 숫자 포맷은 `trim(n, d)`가 뒤쪽 0을 지웁니다.

## 5. 확장 아이디어

- **끝값을 따로 두는 모드** — `baseMin` / `baseMax`를 각각 입력받고, 비율도 `ratioMin` / `ratioMax`로 분리하면 Utopia 방식의 진짜 유동 스케일이 됩니다. `baseAt()`과 `clampCss()`만 고치면 표·내보내기가 따라옵니다
- **스텝 편집** — `STEPS` 배열에 이름을 붙여 10단계·12단계로 늘리거나, 단계별로 `clamp` 대신 `min()` 상한을 주는 옵션
- **폰트 페어링** — 프리뷰의 `--serif` / `--sans`를 셀렉트로 바꾸고, 본문 폰트의 실제 x-height로 광학 보정을 계산
- **측정(measure) 가이드** — 본문 한 줄 글자 수(한글 음절 기준)를 계산해 `ch` 목표선을 프리뷰에 표시
- **URL 공유** — `S`를 압축해 `location.hash`에 넣으면 링크로 설정을 공유 (`file://`에서는 `replaceState` 예외 처리 필요)
- **내보내기 확장** — SCSS 맵, Figma Tokens(JSON), `@custom-media` 등. `jsonCode()` 옆에 붙이면 탭만 늘리면 됩니다
- **베이스라인 스냅** — 프리뷰 요소의 위아래 여백을 `--bl`의 배수로 스냅해 베이스라인 리듬을 실제로 맞추기
- **프리셋 공유/가져오기** — JSON 문자열 붙여넣기로 프리셋 가져오기

## 6. 손보기 전에 알아둘 것

- 프리뷰는 `transform: scale()`로 축소되므로 **좌표 계산 시 반드시 배율로 나눠야** 합니다 (`alignBaseline()` 참고)
- `#frame`은 `overflow:hidden` + 절대 위치입니다. 프레임 높이는 `frame.scrollHeight`로 재고 `#frameWrap`에 배율을 곱해 넣습니다
- 입력 바인딩은 `data-bind="scale.base"` 형태의 경로 문자열 하나로 동작합니다. 필드를 추가하면 `DEFAULTS`에 키를 만들고 마크업에 `data-bind`만 달면 됩니다 (숫자는 min/max 범위를 벗어나면 무시 — 타이핑 중 튐 방지)
- `opticalLeading` / `opticalTracking`을 끄면 모든 단계가 같은 행간·자간이 됩니다
- 색은 전부 CSS 변수입니다(`--paper`, `--ink`, `--accent`, `--tint`, `--grid-edge` …). 다크 테마는 `html[data-theme="dark"]` 한 블록만 고치면 됩니다
