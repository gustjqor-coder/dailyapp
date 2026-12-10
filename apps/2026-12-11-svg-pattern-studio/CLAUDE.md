# CLAUDE.md — SVG Pattern Studio

이 폴더는 **단일 파일** 미니 웹앱입니다. 빌드 도구 없이 `index.html`만 열면 동작합니다.
Claude Code로 이어서 확장할 때 아래 구조와 규칙을 먼저 읽어 주세요.

## 파일 구성

```
2026-12-11-svg-pattern-studio/
├── index.html   # 앱 전체 (HTML + <style> 2블록 + <script> 1블록, ~175KB)
├── README.md    # 기능 요약
├── CLAUDE.md    # 이 문서
└── preview.png  # 대표 스크린샷 (목업 뷰 + Blueprint Iso)
```

`index.html` 안에는 `_1.html`/`_2.html`/`_3.html`을 이어 붙인 흔적이 없습니다(빌드 산출물을 그대로 커밋). 수정은 `index.html`을 직접 편집하면 됩니다.

## 실행 / 확인

```bash
open index.html                                   # macOS
python3 -m http.server 8000                       # 로컬 서버 (선택)
```

외부 요청이 0이어야 합니다. 폰트는 `<style>` 첫 블록의 `@font-face` base64(Inter, JetBrains Mono, latin subset) 하나뿐입니다.

## 구조

```
<script>
 ├─ utils            f() 숫자 포맷, hx()/toHex()/mix()/lum()/inkOn() 색 계산, dataUri()
 ├─ PATTERNS         패턴 메타 10종 (id, name)
 ├─ GEN              패턴별 SVG 마크업 생성기 — GEN.dot(p) … GEN.plus(p)
 ├─ snapRotation()   회전각 → (m,n) 유리 근사 + 초격자 계산
 ├─ metrics(st)      {S, n, cell, W, snap}  ← 타일 크기/셀 수/초격자 크기
 ├─ buildSvg(st,opt) SVG 문자열 생성 (opt.transparent = 목업용 배경 투명)
 ├─ cssText()        내보낼 CSS 텍스트
 ├─ state / PRESETS / PALETTES / SLIDERS / COLORS
 ├─ ui builders      buildSliders, buildColors, buildPatterns, buildPresets, buildMock
 ├─ paint()          캔버스·가이드·배지·목업·코드 패널을 한 번에 갱신
 ├─ export           downloadSvg, downloadPng(scale), saveBlob
 └─ wire()           이벤트 연결, 키보드, init
</script>
```

## 핵심 모델

| 값 | 의미 |
| --- | --- |
| `S` | 타일 한 변(px) = Tile size |
| `n` | 타일 안 셀 수 = `2 × clamp(round(1 + density/100 × 4), 1, 5)` → **항상 짝수(2·4·6·8·10)** |
| `cell` | `S / n` — 모든 제너레이터의 기본 단위 |
| `W` | SVG·CSS 타일의 실제 한 변 = `S × √(m²+n²)` (회전 초격자) |

**왜 짝수 셀인가**: 스태거(홀수 행 오프셋), 2색 교대(스트라이프 k%2, 도트 행), 웨이브 위상이 모두 2행/2열 주기를 쓰기 때문입니다. `S/(2·cell) = n/2`가 정수가 되어야 세로·가로 이음매가 맞습니다. `n`을 홀수로 바꾸면 스태거·2색 패턴에 이음매가 생깁니다.

**회전이 심리스한 이유**: 임의 각도로 회전한 격자는 축 정렬 사각 타일과 주기가 맞지 않습니다. 그래서 `tan θ ≈ n/m`인 정수쌍(분모 ≤10)으로 각도를 스냅하고, 그 격자의 주기 벡터가 만드는 정사각 초격자 `W = S√(m²+n²)`를 타일 크기로 사용합니다. `<pattern patternTransform="rotate(θ')">`가 무한 평면을 채우므로, `W×W`로 잘라 반복하면 경계가 정확히 맞습니다.

**테두리 래핑**: 패턴 콘텐츠는 타일 경계 밖(인덱스 −1 … n+1)까지 그립니다. `<pattern>`이 타일 밖을 잘라내므로, 이웃 타일에서 넘어오는 부분이 자동으로 채워져 경계에서 도형이 끊기지 않습니다. 새 제너레이터를 추가할 때도 이 규칙(중심이 경계 밖인 요소까지 그림)을 지키세요.

**색**: 겹침으로 인한 이중 어두워짐을 막으려고 획마다 alpha를 주지 않고, `<g opacity>`로 그룹 불투명도를 적용합니다. 옅은 색이 필요하면 `mix(fg, bg, t)`로 색 자체를 섞습니다.

## 확장 아이디어

1. **패턴 추가** — `GEN`에 함수를 넣고 `PATTERNS`에 `{id,name}`을 추가. 입력은 `{S,n,cell,wt,stg,fg,fg2,bg}`. `n` 짝수·경계 래핑 규칙만 지키면 나머지는 자동.
2. **비정사각 타일** — 육각형·허니컴은 정사각 초격자에 담기지 않습니다. `buildSvg`의 `W`를 `{Wx,Wy}`로 일반화하고 CSS `background-size`를 `Wxpx Wypx`로 바꾸면 육각 타일도 심리스로 내보낼 수 있습니다.
3. **CSS 변수 출력** — `--pattern-size`, `--pattern-ink` 형태로 뽑아 테마 전환에 쓰기.
4. **타일 프리뷰 확대** — `buildSvg(st,{single:true})`로 한 타일만 보여주는 인스펙터(현재는 초격자를 그대로 반복).
5. **PNG 타일셋 내보내기** — 3×3 또는 4×4 이어붙인 시트 + `tile.json`(메타)로 게임·패키지 파이프라인에 바로 투입.
6. **URL 공유** — 상태를 `location.hash`에 직렬화(앱 1·5가 쓰는 방식과 동일).
7. **접근성** — 슬라이더에 `aria-valuetext`(예: "48 픽셀"), 캔버스에 패턴 이름을 주는 `role="img" aria-label`.

## 주의

- `Gen` 함수는 문자열을 반환하며, 숫자는 `f()`로 2자리까지 반올림해 넣습니다(SVG 용량 절감).
- 목업 뷰는 `buildSvg(..., {transparent:true})`를 써서 카드·버튼 위에 패턴만 얹습니다.
- PNG 내보내기는 `Image` + SVG data URI → Canvas. 외부 참조가 없어 taint되지 않습니다. 4096px에서 상한을 둡니다.
- `window.__studio`는 검증용 핸들입니다(`set`, `build`, `metrics`, `setView`, `shuffle` …). 프로덕션에서 제거하지 않아도 무해하지만, 숨기려면 IIFE 끝에서 지우면 됩니다.
