# CLAUDE.md — Wave & Section Divider Studio

Claude Code로 이어서 확장할 때의 구조 안내입니다. 빌드 도구는 없고 `index.html` 한 파일입니다.

## 파일 구조

```
index.html
├── <style>        디자인 토큰(:root / [data-theme="dark"]) · 3열 셸 · 컨트롤 · 스테이지 · 랜딩 목업 · 반응형
├── <body>         상단바 / 좌: Shape·Stack·Geometry·Seed·Placement / 중앙: Stage + Export Dock / 우: Palette·Looks·Presets·Contrast
└── <script>       한 개의 IIFE (아래 3블록이 이어짐)
    ├─ fonts       Inter · JetBrains Mono woff2 서브셋을 base64로 즉시 주입
    ├─ engine      색 유틸 · 시드 RNG · 셰이프 6종 · 경로 생성 · dividerModel · 직렬화(SVG/CSS/React)
    └─ app         상태 · 스테이지 렌더 · 스케일 fit · 내보내기 · 프리셋 · localStorage
```

## 좌표계와 파이프라인

디바이더는 항상 **1440 × H viewBox**, `preserveAspectRatio="none"`입니다. 목업은 Desktop 1440 / Mobile 390 논리 폭으로 렌더한 뒤 `transform: scale()`로 스테이지에 맞춥니다.

```
shapePoints(shape, c, rng)  →  { pts: [[u, y∈-1..1]], smooth }        [형태별 정규화 곡선]
buildLayerPts(st, W, H, i, n) → { pts: [[x, y]], smooth }              [레이어별 기준선 + 진폭 + 시드 + flip]
pathD(pts, W, H, edge, smooth) → 'd'  (bottom: 곡선 + L W H L 0 H Z / top: y→H-y 뒤 역순 + Z)
dividerModel(st, opts)      → { W, H, edge, bandBg, prefix, grads[], groups[] }
  ↳ svgFromModel / svgExportPretty / cssFromModel / reactFromModel
```

`dividerModel()` 하나가 **스테이지·룩 썸네일·3가지 내보내기·PNG 래스터**의 단일 출처입니다.

## 주요 함수 / 상수

| 함수 / 상수 | 역할 |
| --- | --- |
| `state` / `DEF` | 앱 전체 상태. `localStorage['wds.state.v1']`에 120ms 디바운스 저장 |
| `LOOKS` | 내장 룩 8종(셰이프·레이어·높이·진폭·복잡도·간격·페이드·시드·위치·3색) |
| `SHAPE_SALT` | 셰이프별 RNG 솔트. `layerRng(seed, layer, shape)`로 층마다 독립 리듬 |
| `shapePoints()` | 6셰이프의 정규화 점 목록. `wave`·`blob`·`double`은 smooth(true), `peaks`·`tilt`·`steps`는 각진 폴리라인 |
| `buildLayerPts()` | `maxAbs`로 정규화 후 `A = amplitude/100 · H · 0.36` 진폭, 기준선은 `[0.07H+A, 0.93H−A]` 안에서 Spread로 압축. y는 `1.5..H−1.5`로 클램프 |
| `pathD()` | `bottom`은 아래로 채움, `top`은 y를 뒤집고 점 순서를 역전해 위로 채움. `steps`는 수평 런 뒤 같은 x에서 수직 점프 |
| `dividerModel()` | 레이어별 그라데이션 `startCol = mix(crest, target, 0.10+0.62·t) → target`, `opacity = 1 − fade·(1−t)`, 앞층은 항상 1. `edge==='split'`이면 H/2로 두 세트를 만들어 위쪽은 `translate(0 h) scale(1 -1)`로 뒤집음 |
| `svgExportPretty()` | `width/height`와 XML 선언 없이 `<svg xmlns … viewBox>`로 내보내는 SVG 파일용 |
| `cssFromModel()` | svg를 따옴표 치환 후 `encodeURIComponent` → `data:image/svg+xml,…` |
| `reactFromModel()` | JSX용 camelCase(`preserveAspectRatio`, `fillOpacity`, `stopColor`) TSX 컴포넌트 |
| `renderStage()` | 상태 → 목업 CSS 변수(`--hero-bg`, `--hero-ink`, `--content-bg`, `--crest`, `--cta-ink` 등)와 `#mDivider` SVG |
| `fitStage()` | rAF 스로틀. `mock.offsetHeight`로 페이지 높이를 재서 `scale = min(availW/W, availH/(34+pageH))` |
| `downloadPNG(scale)` | 내보내기 SVG를 Blob URL → `Image` → Canvas → `toBlob` (1× 1440×H / 2× 2880×2H) |
| `window.__wds` | 테스트 훅: `state` setState() model() svg() css() react() codeFor() refresh() fitStage() presets LOOKS DEF |

## 주의

- **경계 이음매**: `bottom`은 앞층 색이 `bottomBg`, `top`은 앞층 색이 `topBg`여야 섹션 배경과 이음매 없이 만납니다. 목업 밴드 배경(`bandBg`)은 반대로 `bottom`이면 `topBg`, `top`이면 `bottomBg`입니다.
- **그라데이션 방향**: `bottom`은 y1=0(크레스트)→y2=1(섹션 색), `top`은 스톱을 뒤집어 y1=0(섹션 색)→y2=1(크레스트)로 그립니다. `split`은 local 좌표 기준 bottom 설정을 위쪽 `<g transform="translate(0 h) scale(1 -1)">`에 재사용합니다.
- **id 충돌**: 그라데이션 id는 `prefix`(`mk` 목업 · `lk{i}` 룩 썸네일 · `wd` 내보내기 · `tb-*` 썸네일)로 구분합니다. 목업은 렌더마다 innerHTML을 새로 씁니다.
- **모바일 목업**: 분리된 밴드 높이는 `height × 0.55`로 줄이고, 히어로 3번째 특징 카드는 CSS로 숨겨 760px 내외 높이를 유지합니다.
- **목업 텍스트 잉크**는 `inkOn()`(상대휘도 0.42 기준)과 `ctaInkOn()`(흰/검 중 대비 높은 쪽)으로 계산합니다. `--hero-card` 등 반투명 표면도 라이트/다크 히어로에 따라 달라집니다.
- **컨트롤 레이아웃**: 1600×1028에서 좌우 레일 내부 스크롤이 없어야 하고(약 946px), 스테이지 높이는 `flex:1` + 도크 272px 고정입니다. 좌측 `tipcard`를 늘리면 레일이 넘칩니다.
- **Playwright**: `page.screenshot(full_page=True)`는 목업 높이를 왜곡하므로 뷰포트 캡처를 사용합니다.

## 다음 확장 아이디어

- 셰이프에 `noise / ridge / scallop` 추가 — `shapePoints()`에 분기 하나와 `SHAPE_SALT`만 더하면 썸네일·내보내기까지 자동 반영됩니다.
- 디바이더 2장 조합(위·아래 경계 동시 미리보기), SVG 필터(그레인·블루), Web Component(Vue/Svelte) 내보내기 탭.
- 상태를 URL 해시에 실어 공유 가능한 퍼머링크 만들기.
