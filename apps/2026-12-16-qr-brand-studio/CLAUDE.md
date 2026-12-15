# CLAUDE.md — QR & Brand Badge Studio

Claude Code로 이어서 확장할 때의 구조 안내입니다. 빌드 도구는 없고 `index.html` 한 파일입니다.

## 파일 구조

```
index.html
├── <style>            디자인 토큰(:root / [data-theme="light"]) + 레이아웃 + 컨트롤 CSS
├── <body>             마크업 (좌: Content/EC/Proof spec/Shortcuts, 중앙: Stage+Dock, 우: Modules/Color/Logo/Scan health)
├── <script> 1         window.__INTER_B64__ / __JBMONO_B64__  ← 폰트 서브셋(woff2 base64). UI 폰트로도 재사용
├── <script> 2         QREngine — QR 생성 엔진 (의존성 0)
└── <script> 3         스튜디오 앱 (state · buildSVG · UI 바인딩 · 내보내기 · 프리셋)
```

## QREngine (script 2)

| 함수 | 설명 |
| --- | --- |
| `QREngine.encode(text, 'L'|'M'|'Q'|'H')` | `{version, size, modules, mask, ecl, bytes, capacity, eci}` 반환. Byte 모드 + (비ASCII면) ECI 26 |
| `QREngine.capacityBytes(ver, ecl)` | 해당 버전·레벨의 바이트 용량 |
| `LEVEL_RECOVERY` | L 7% · M 15% · Q 25% · H 30% (로고 손상량 계산에 사용) |

내부 순서: 비트스트림 → 블록 분할 → RS ECC(`rsDivisor`/`rsRemainder`) → 인터리브 → `buildMatrix`(타이밍·파인더·정렬·포맷·버전 정보·지그재그 배치) → 8개 마스크 페널티 비교 → 최종 매트릭스.

주의해서 볼 지점:
- **정렬 패턴은 파인더와 겹치는 3개만 건너뜁니다** (`(cx<9&&cy<9) || …`). 타이밍 줄 위의 정렬 패턴(`(22,6)` 등)은 반드시 그려야 합니다.
- **ECI 지정자는 세그먼트(모드)보다 앞**에 옵니다. 순서가 바뀌면 디코더가 모드를 잘못 읽습니다.
- 포맷 정보 비트는 레벨 **키 문자열**로 조회합니다(`LEVEL_BITS[eclKey]`). 인덱스(0–3)를 넘기면 L·Q가 M으로 나옵니다.

## 앱 레이어 (script 3)

| 함수 / 상수 | 역할 |
| --- | --- |
| `state` / `DEFAULTS` | 앱 전체 상태. `merge()`로 부분 패치, `localStorage['qrbs.state.v2']`에 저장 |
| `contentOf(st)` | URL·Wi-Fi·vCard·텍스트 → 실제 페이로드 문자열 (`wifiString`, `vcardString`) |
| `buildSVG(st, {export})` | **미리보기와 내보내기의 단일 출처.** `{svg, w, h, qr, modulePx}` 반환, 용량 초과면 `{error}` |
| `SHAPES[style](x,y)` | 모듈 도형 경로(모듈 단위 좌표, `M…z` 문자열) |
| `modulePath(mod, N, style)` | 파인더 영역을 제외한 전체 모듈을 한 개의 `<path d>`로 합침. Square는 가로 런 병합 |
| `eyeShape(style, x0, y0)` | `{ring, core}` — ring은 `fill-rule="evenodd"`로 구멍을 냄 |
| `logoRect(N, scale%)` | 배지 사각형을 **모듈 격자에 스냅**(짝수 모듈)해 녹아웃 경계를 칼같이 유지 |
| `logoMarkup(st, N, rect)` | 모노그램/심볼/업로드 이미지. 심볼은 `<g clip-path>`(바깥) 안에 `<g transform>`(안쪽) — 클립이 변환의 영향을 받지 않게 하는 구조 |
| `exportPNG(scale)` | SVG → Blob URL → `<img>` → `<canvas>` → `toBlob` → 다운로드 |
| `PRESETS` / `customPresets` | 내장 6종, 내 프리셋은 `localStorage['qrbs.presets.v2']` |
| `window.__studio` | 테스트용 API: `setState`, `buildSVG`, `exportPNG`, `presetNames`, `content`, `health`, `reset` |

### 좌표계

- 모듈 도형은 **모듈 단위(1 = 1모듈)** 로 그리고 `<g transform="translate(qx,qy) scale(qm)">`로 배치합니다. `qx,qy`는 이미 `4모듈(quiet zone) × qm`만큼 안쪽입니다.
- 카드/배지의 텍스트는 **px 단위**이고 같은 `<svg viewBox>` 안에서 그려집니다.
- 그라데이션은 `gradientUnits="userSpaceOnUse"` + 모듈 단위 좌표(0..N)로 정의합니다.

### 손대기 쉬운 지점

- 새 모듈 스타일: `SHAPES`에 함수 추가 + `#modSeg`에 칩 추가.
- 새 눈 스타일: `eyeShape`에 분기 추가 + `#eyeSeg` 칩 추가. **링 두께 1모듈, 중앙 3모듈 비율은 유지**해야 스캔됩니다.
- 새 심볼: `SYMBOLS`에 24×24 path 추가(자동으로 그리드에 나타남).
- 새 프레임: `buildSVG`의 geometry 분기(`badge`/`card` 블록)에 추가하고 `frameSeg` 버튼을 늘립니다.

## 다음 확장 아이디어

1. **일괄 생성** — CSV로 여러 개 QR(테이블 번호·좌석·제품 SKU)을 한 번에 SVG/PNG 묶음(ZIP)으로.
2. **동적 QR 안내** — 짧은 리다이렉트 URL을 쓰는 경우를 가정한 UTM 빌더, 링크 만료 안내 문구.
3. **인쇄 시트** — A4/Letter 용지에 배지 여러 장을 재단선과 함께 배치(N-up) + PDF 내보내기.
4. **스캔 시뮬레이터** — 현재 매트릭스를 블러·저해상도·원근 왜곡을 적용해 캔버스에 그려 "작은 크기에서도 읽히는지" 미리 보여 주기.
5. **애니메이션 QR** — 모듈 등장 순서·스캔 스윕을 SVG `<animate>`로 만들어 GIF/WebM으로.
6. **디자인 토큰 연동** — Day 1 Swatch Lab 팔레트를 URL 해시로 불러와 QR 색에 바로 적용.
7. **접근성/인쇄 검사 강화** — 배경 패턴 대비, 최소 인쇄 크기(모듈 0.4mm), CMYK 근사 경고.
