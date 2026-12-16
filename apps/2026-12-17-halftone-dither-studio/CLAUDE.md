# CLAUDE.md — Halftone & Dither Studio

Claude Code로 이어서 확장할 때의 구조 안내입니다. 빌드 도구는 없고 `index.html` 한 파일입니다.

## 파일 구조

```
index.html
├── <style>        디자인 토큰(:root / [data-theme="dark"]) · 3열 셸 · 컨트롤 · 반응형
├── <body>         좌: Source/Screen/Inks/Plate, 중앙: Stage + Dock, 우: Tune/Output/Saved/Keys
└── <script>       한 개의 IIFE (아래 4개 블록이 이어져 있음)
    ├─ fonts       Inter · JetBrains Mono woff2 서브셋을 base64로 즉시 주입
    ├─ samples     내장 이미지 5종을 절차적으로 그리는 함수 (1200×800)
    ├─ engine      상태 · LUT 톤 · 기하 생성 · 페인트
    └─ app         UI 바인딩 · 내보내기 · 프리셋 · localStorage
```

## 좌표계와 파이프라인

아트보드는 항상 **1200 × 800**(3:2)입니다. 미리보기 캔버스만 `PREV = min(2, devicePixelRatio)` 배율로 더 크게 그립니다.

```
drawSource()   → srcCanvas(1200×800) + srcData(ImageData)      [소스/업로드 때만]
buildLUT()     → LUT[256]  (contrast · gamma · invert)
applyTones()   → cov[W*H]  Float32  = LUT[luminance]  (잉크 피복률: 밝을수록 0)
buildGeom()    → groups[]  { col, type, data, path }           [스크린/피치/각도/잉크 때]
paint(ctx,s)   → 종이 → 언더 그레인 → 잉크 그룹 순서대로 → 오버 그레인
```

`paint()`는 **미리보기·PNG 1×·PNG 2×가 공유**합니다. `paint(ctx, 2)`는 `setTransform(2,0,0,2,0,0)`만 다르므로 결과 픽셀이 같습니다.
`toSVG()`는 **같은 `groups[]`** 를 벡터 패스로 직렬화하므로 화면과 SVG가 같은 기하입니다(래스터화 없음).

## 주요 함수

| 함수 / 상수 | 역할 |
| --- | --- |
| `state` / `DEF` | 앱 전체 상태. `localStorage['hds.state.v1']`에 220ms 디바운스로 저장 |
| `LOOKS` | 내장 룩 6종(종이·잉크·피치·각도·대비·감마·게인·그레인·밀도) |
| `SEP` | 잉크별 분판 창 `[tone start, tone span, max coverage, exponent]` |
| `AOFF` | 잉크별 스크린 각도 오프셋. 기본은 전부 0 — **같은 각도·같은 피치라 도트가 동심으로 겹칩니다.** 각도를 벌리면 로제트 무늬가 생깁니다 |
| `buildDots()` | 원형/다이아몬드. 회전 격자를 캔버스 대각선 크기로 깔고, 셀 중심을 `R(angle)`로 돌려 배치한 뒤 그 점에서 톤을 **쌍선형 샘플링** |
| `buildLines()` | 행마다 폭 배열을 만들어 위/아래 외곽선을 잇는 폴리곤. 캔버스 네 모서리를 역회전해 필요한 u 구간만 계산 |
| `buildDither()` | 셀(≈pitch/2) 블록 평균 → 잉크별로 **각각** FS(서펜타인) 또는 Bayer → 가로 런 병합 |
| `sampleCov(x,y)` | cov 배열 쌍선형 보간. 하프톤 셀 중심 톤을 얻는 단일 경로 |
| `buildPath(g)` | `Path2D` 생성(원호/다이아몬드/폴리곤/사각형). `paint()`가 `fill()` 한 번으로 칠함 |
| `svgPath(g)` | 같은 데이터를 `d` 문자열로. 도트는 `M…a…`, 디더는 `M…h…v…z` |
| `paint(ctx, scale)` | 종이 → 그레인(0.62·grain) → 잉크(`density` 알파) → 그레인(0.4·grain) |
| `renderNow(tone, geom)` | 즉시 다시 그리기. `schedule()`은 rAF로 합칩니다(슬라이더 드래그용) |
| `fit()` | 스테이지 크기에 맞춰 `#board`의 px 크기 계산(ResizeObserver) |
| `window.__hds` | 테스트 훅: `state() marks() groups() toSVG() paint() setSample() setAlgo() applyLook() svgEst()` |

## 손대기 쉬운 지점

- **새 스크린 추가**: `groups` 타입(`dot`/`dia`/`poly`/`rect`) 중 하나로 `build*()`를 만들어 `buildGeom()` 분기에 연결하고, `buildPath`·`svgPath`에 그 타입이 이미 있으면 그대로 동작합니다.
- **새 잉크 분판 감각**: `SEP[n]`의 창과 지수만 바꿔도 결과가 크게 달라집니다. 창이 겹칠수록 두 잉크가 동시에 차오릅니다.
- **로제트/무아레**: `AOFF`를 `[0, 30, -30]`처럼 벌리면 두 격자가 간섭해 망점 무늬가 생깁니다. 같은 각도가 가장 깔끔합니다.
- **새 룩**: `LOOKS`에 항목 하나 추가하면 도크에 자동으로 나타납니다.
- **용지 질감**: `buildGrain()`이 128×128 RGBA 노이즈를 만들어 PNG data URL로도 보관합니다(SVG 패턴용). 타일이 커지면 SVG 용량이 빠르게 늘어납니다.

## 다음 확장 아이디어

1. **아트보드 비율 선택** — 1:1(앨범 커버), 4:5(포스터), 16:9. `W/H` 상수를 상태로 옮기고 `fit()`·커버 드로우만 고치면 됩니다.
2. **CMYK 4색 분판** — 잉크 4개 + 잉크별 각도(0/15/45/75°)와 GCR/UCR 커브. `SEP`를 4색용으로 확장.
3. **인쇄 시트(N-up)** — A4/Letter에 여러 장을 재단선과 함께 배치해 PDF로. Day 13 Frame Studio의 캔버스 배치 코드 재사용.
4. **사진 보정 선행** — 레벨·커브·부분 닷지/번, 크롭과 회전. `applyTones()` 앞단에 처리 단계 추가.
5. **듀오톤 프리셋 라이브러리** — 잉크 이름(Pantone/Riso 번호)과 실제 잉크 견본, 종이 재고(뱅크·크라프트) 선택.
6. **애니메이션 내보내기** — 피치·각도가 서서히 흐르는 루프를 WebM/GIF로(캔버스 프레임 캡처).
7. **SVG 최적화** — 도트 반지름을 0.1px로 양자화한 뒤 같은 반지름끼리 `<path>`를 묶거나 `<use>`로 재사용해 1MB → 300KB 수준으로.
