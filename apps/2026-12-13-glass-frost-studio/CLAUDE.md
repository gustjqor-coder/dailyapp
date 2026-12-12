# CLAUDE.md — Glass & Frost Studio

글래스모피즘 표면을 조율하고 CSS · Tailwind · JSX · JSON으로 내보내는 단일 파일 스튜디오.
이 문서는 Claude Code(또는 다른 도구)로 이 앱을 이어서 확장할 때의 지도입니다.

## 실행 / 구조

```bash
cd dailyapp/apps/2026-12-13-glass-frost-studio
python3 -m http.server 8000     # 또는 open index.html (file:// 동작)
```

```
2026-12-13-glass-frost-studio/
├── index.html   # 앱 전체 (HTML + CSS + JS + base64 폰트 2종)  ~190KB
├── README.md    # 사용자용 기능 설명
├── CLAUDE.md    # 이 문서
└── preview.png  # 대표 상태 스크린샷 (3200×2056, DPR 2)
```

빌드 없음. `index.html` 안의 `<style>` 2블록(첫 블록은 `@font-face`, 둘째는 앱 CSS)와
마지막 `<script>` 하나(IIFE)가 전부입니다.

## 화면 구조

```
.app
├── header.topbar        브랜드 · Shuffle / Reset / 테마
└── main.shell (CSS grid: 300px | 1fr | 350px)
    ├── aside.rail.left  Background scene · Glass preset · Surface controls
    ├── section.stage-wrap
    │   ├── .stage-bar   씬 이름 · 스케일 · Background/Grid/Reset layout
    │   └── .stage
    │       ├── .scene[data-scene]       배경 그라데이션(전체 bleed)
    │       ├── .gridlayer              12×10 오버레이
    │       ├── .layer[data-comp]       760×640 디자인 캔버스 (transform scale)
    │       │   ├── .deco#deco          오브 · 도형 · 포스터 타이포 · 푸터
    │       │   └── .card.glass ×6      nav / metric / media / toast / chips / dock
    │       └── .hint
    └── aside.rail.right Export(4탭) · Custom presets · Legibility check
```

## 상태와 데이터 흐름

단일 `state` 객체가 진실 원천입니다 (`window.__gf.state`로 디버깅 가능).

```js
state = {
  scene, blur, sat, bri, tint, tintA,
  border, borderA, angle, glow, radius, noise,
  theme, tab, grid, deco, pos: { [cardId]: {x, y} }
}
```

- `PKEYS` = 표면값 키 목록. 프리셋·저장·내보내기 모두 이 배열을 순회합니다.
- `DEFAULTS` = vision / 30px / white 18% / border 1.3px·74% / glow 52 / radius 26 / noise 14.
- 변경 경로: 입력 이벤트 → `state` 갱신 → `onSurfaceChange()` → `applyGlass()` · `renderContrast()` · `renderCode()` · `markPreset()` → `persist()`(120ms 디바운스, `localStorage['gf.state.v1']`).
- 씬 전환만 `applyScene()`(데코 재렌더 + 잉크색)을 추가로 호출합니다.
- 저장 프리셋은 `localStorage['gf.presets.v1']`에 `{id, name, p}` 배열(최대 24개). 씬은 저장하지 않습니다.

## 핵심 함수

| 함수 | 역할 |
| --- | --- |
| `surfaceParts()` | **단일 계산 출처.** `{bg, edge, shadow, filter, noise}` 문자열을 만든다. 화면과 4개 내보내기가 모두 이 값을 쓴다. |
| `applyGlass()` | `surfaceParts()` 결과를 `.layer`의 `--g-*` 변수에 꽂는다. |
| `applyScene()` | `#scene`의 `data-scene` 교체, `#deco` 렌더, `--card-ink`·`color` 설정, 썸네일 aria-pressed 동기화. |
| `decorHTML(sc)` | `SCENES[id]` 설정으로 오브(`.orb`)·도형(`.dsh`)·포스터 텍스트·푸터를 문자열로 생성. |
| `renderContrast()` | 씬 기준색 + 틴트 + 밝기 + 시엔을 합성해 WCAG 대비를 **추정**하고 등급·조언 표시. |
| `renderCode()` | `CODE[state.tab]()` 결과를 `<pre>`에 넣고 줄 수·바이트 표시. |
| `cssCode/twCode/jsxCode/jsonCode()` | 탭별 내보내기 생성기. 수치 포맷은 `fx()`(소수 3자리 반올림). |
| `buildControls()` | `CONTROLS` 배열 + tint 컬러 행을 DOM으로 생성, range `--p` 트랙 채움 처리. |
| `fit()` | `matchMedia('(max-width:639px)')`로 wide/narrow 결정. wide는 `min((w-44)/760, (h-44)/640)`을 0.4–1.3으로 클램프해 `--scale` 설정. |
| `restorePositions()` / `resetLayout()` / `clampCard()` | 카드 위치 복원·초기화·캔버스 경계 클램프(760×640 − 카드 크기). |
| `copyText()` | Clipboard API → 실패 시 hidden textarea + `execCommand` 폴백. |

## CSS 계약

- `.glass` — `border-radius: var(--g-radius)`, `background-image: var(--g-bg)`, `backdrop-filter: var(--g-filter)`, `box-shadow: var(--g-shadow)`, `isolation: isolate`.
- `.glass::before` — `padding: var(--g-border)` + `mask`/`mask-composite: exclude` + `background: var(--g-edge)` = 스페큘러 링.
- `.glass::after` — `background-image: var(--g-noise-img)`(feTurbulence data URI) + `opacity: var(--g-noise)` + `mix-blend-mode: overlay`.
- `.glass > *` 는 `z-index:1`로 그레인·보더 위에 올라갑니다.
- 카드 위치는 `.layer[data-comp="wide"] .card[data-id="…"]` 규칙이 초기값, 드래그하면 인라인 `left/top`이 덮습니다.
- narrow 모드는 `.layer[data-comp="narrow"]`에서 `position:relative !important`로 흐름 배치하고 데코 텍스트/푸터를 숨깁니다.
- 좌우 레일은 `.panel{min-width:0}` + `.code{max-width:100%}` 덕분에 `white-space: pre` 코드가 그리드를 밀어내지 않습니다.

## 확장 아이디어

1. **배경 이미지 업로드** — `FileReader.readAsDataURL`로 사진을 `.scene` 배경에 깔고, 블러 뒤 디테일을 실제 사진으로 시험. (현재는 도형·타이포로 대체)
2. **스크롤/히어로 프리뷰** — 카드 세트를 sticky 헤더 + 스크롤 콘텐츠로 바꿔 “콘텐츠가 지나갈 때”의 프로스트를 보여 주기.
3. **실제 픽셀 대비 측정** — `html2canvas` 없이 `CanvasRenderingContext2D` + `drawImage`는 DOM을 못 읽으므로, 대신 `element.computedStyleMap()` 기반 근사나 WebGL 백드롭 샘플링을 검토.
4. **URL 공유** — `location.hash`에 압축 상태(base64)를 넣어 링크로 표면 공유. Day 1 앱의 해시 저장 패턴 참고.
5. **다중 레이어 스택** — 표면 위에 한 겹 더 얹는 “double glass”(카드 안의 배지 등) 변형과 그에 맞는 내보내기.
6. **다크/라이트 자동 잉크** — 씬 잉크를 고정값 대신 `renderContrast()` 결과에 따라 자동 전환.
7. **프리셋 PNG 카드** — 저장 프리셋을 썸네일(캔버스 렌더)로 보여 주기.

## 손볼 때 주의

- **수치를 바꾸면 `surfaceParts()`만 고치세요.** 화면 CSS 변수와 4개 내보내기가 같은 문자열을 공유하므로, 한 곳만 바꾸면 미리보기와 코드가 어긋납니다.
- **디자인 좌표계는 760×640입니다.** 카드 `left/top`·데코 `%`·`clampCard()`·`fit()` 상수가 모두 이 값에 묶여 있습니다. 캔버스 비율을 바꾸면 네 곳을 함께 수정하세요.
- **드래그 델타는 `curScale`로 나눠야** 합니다(캔버스가 `transform: scale()`로 축소/확대되므로).
- **좁은 화면 판정은 CSS와 JS가 같은 미디어쿼리(639px)** 를 봅니다. 한쪽만 바꾸면 캔버스가 0 높이로 접힙니다.
- **폰트는 base64 내장**입니다. 새 폰트를 넣으면 파일 크기가 빠르게 커집니다(현재 Inter + JetBrains Mono 가변 폰트로 ~120KB).
- **가독성 수치는 근사치**입니다. 실제 카드 픽셀을 샘플링하지 않으므로 UI에 “estimate” 라벨을 유지하세요.
- 스크린샷은 viewport 캡처를 사용하세요(`full_page`는 `dvh` 레이아웃을 왜곡합니다).
