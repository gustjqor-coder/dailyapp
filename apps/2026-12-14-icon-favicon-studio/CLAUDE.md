# CLAUDE.md — Icon & Favicon Kit Studio

앱 아이콘을 512² 마스터에서 조율하고, 플랫폼 목업에서 확인하고, 파비콘 키트로 내보내는 단일 파일 스튜디오.
이 문서는 Claude Code(또는 다른 도구)로 이어서 확장할 때의 지도입니다.

## 실행 / 구조

```bash
cd dailyapp/apps/2026-12-14-icon-favicon-studio
python3 -m http.server 8000     # 또는 open index.html (file:// 동작)
```

```
2026-12-14-icon-favicon-studio/
├── index.html   # 앱 전체 (HTML + CSS + JS + base64 폰트 2종 + Inter 서브셋 1종)  ~225KB
├── README.md    # 사용자용 기능 설명
├── CLAUDE.md    # 이 문서
└── preview.png  # 대표 스크린샷 (3200×2056, DPR 2)
```

빌드 없음. `<style>` 2블록(첫 블록은 `@font-face`, 둘째는 앱 CSS)과 마지막 `<script>` 하나(IIFE)가 전부입니다.
디버깅용 핸들: `window.__kit` (`state` getter, `set()`, `apply()`, `render()`, `iconSVG()`, `makePNG()`, `parseCustom()`).

## 화면 구조

```
.app
├── header.topbar        브랜드(현재 아이콘을 32px로 렌더) · 테마/가이드 · Reset · Copy head tags
└── main.shell (CSS grid areas: left | stage | right)
    ├── aside.rail-left  Foreground · Background · Geometry · Finish
    ├── section.stage
    │   ├── .art-col     .well(아트워크 + 세이프존 가이드) · .spex(3스펙) · 프리셋 8 · Legibility
    │   └── .mock-col    iOS 홈 · Android 마스크 · 브라우저 탭 · macOS 독 · Windows 작업 표시줄 · 채팅 아바타 · 북마크 바
    └── aside.rail-right Export kit(HTML/Manifest/SVG · 복사 · 다운로드 5종) · Saved presets
```

## 상태와 데이터 흐름

단일 `S` 객체가 진실 원천입니다 (`DEFAULT`에 프리셋 부분 상태를 덮어씀).

```js
S = {
  bg:'linear'|'solid'|'radial'|'glass', c1, c2, angle,
  fg:'symbol'|'monogram'|'custom', symbol, mono, monoWeight, monoTrack, monoSize,
  customMarkup, customVB,
  size, dx, dy, rot, radius, squircle,
  ink:'auto'|'white'|'ink', border, gloss, texture, shadow,
  guides, mockGrid, exportTab, appName, shortName, theme
}
```

- 변경 경로: 입력 이벤트 → `S` 갱신 → `syncUI()`(컨트롤 되비추기) → `render()`(모든 SVG 재생성 + 코드 + 가독성) → 필요 시 `persistTheme()`.
- 슬라이더는 `requestAnimationFrame` 스로틀(`scheduleRender()`). 앱 이름 입력만 `renderLabels()` + `renderCode()`로 아이콘 재생성을 건너뜁니다.
- 프리셋·Reset은 `applyState(partial)` — `DEFAULT`에 덮되 `theme`·`guides`·`mockGrid`·`exportTab`·`appName`·`shortName`은 유지합니다.
- 저장 프리셋은 `localStorage['iconkit.presets.v1']`에 `{id, name, state}` 배열(최대 24개), 테마는 `['iconkit.theme.v1']`.

## 핵심 함수

| 함수 | 역할 |
| --- | --- |
| `iconSVG(st, opts)` | **단일 출처 생성기.** 스테이지·목업 9슬롯·프리셋 썸네일·SVG 내보내기·PNG 래스터가 모두 이 함수를 씁니다. |
| `opts` | `size`(px) · `prefix`(id 접두사, 없으면 자동 uid) · `standalone`(xmlns + width/height) · `mask:'circle'` · `embedFont` |
| `shapePath(r, squircle)` | 클립·배경·베벨이 공유하는 도형 경로. 스쿼클은 초타원 `|x|^n+|y|^n=1`, `n = 2 + 18·(1 − r/50)³`, 168점 샘플. **r=22% → n≈5(애플 근사), r=50% → 원, r=0% → 사각** |
| `linCoords(angle)` | CSS 각도(0°=위, 90°=오른쪽) → `x1,y1,x2,y2` |
| `inkFor(st)` | Auto 잉크: `c1`·`c2` 가중 휘도 > 0.42면 잉크색, 아니면 흰색 |
| `fgMarkup(st, ink, box, id)` | 전경 그룹. `box = 512·size/100`, 심볼은 `scale(box/24)` 후 `translate(-12 -12)`, 모노그램은 `<text>` + `font-weight/letter-spacing` |
| `customInner(st, box)` | 붙여넣은 SVG를 viewBox 비율로 `box`에 맞춰 중앙 정렬, 래퍼 `<g>`에 `fill="currentColor"` |
| `contrast(a,b)` / Legibility | 스톱 2개의 잉크 대비를 WCAG로 계산 → `AA text`(≥4.5) / `3:1 graphic`(≥3) / `Below 3:1` |
| `htmlTags() · manifestJSON() · svgCode()` | 내보내기 3탭 생성기, `CODE[exportTab]` |
| `hl(code, lang)` | 이스케이프 후 태그·문자열·JSON 키만 토큰으로 감싸는 가벼운 하이라이터 |
| `makePNG(size)` | `iconSVG({standalone:true, size:1024, embedFont: 모노그램})` → data URI → `<img>` → canvas `drawImage` → `toBlob` |
| `parseCustom(text)` | DOMParser + 새니타이즈(`script/foreignObject/iframe/image/use/style/link/animate`, `on*`, 비-`#` href/src, `url()` 스타일 제거) 후 `{markup, vb}` |
| `copyText(text)` | Clipboard API(보안 컨텍스트) → hidden textarea + `execCommand` 폴백 |
| `syncUI()` | `data-bind`·`data-color`·`data-hex`·`data-seg`·`data-toggle`·`data-pane`·`data-when`을 `S`에 맞춤 |
| `render()` | `#artHost`·`#brandMark`·`[data-slot]` 9곳 재생성 + 메타·가독성·프리셋 표시·코드 |

## SVG 레이어 순서

`iconSVG`는 모두 같은 `clipPath`(도형) 안에서 아래 순서로 쌓습니다.

1. 배경 — solid rect / linear·radial gradient / glass(베이스 + 액센트 글로우 + 하이라이트 3겹)
2. 광택 — 흰색 세로 그라데이션 + 상단 타원 시엔 (심볼 **아래**)
3. 전경 — 심볼/모노그램/커스텀 + `feDropShadow`(옵션)
4. 내측 베벨 링 — 같은 도형 경로를 `stroke-width 3.4`로 그리고 클립해 절반만 남김(위 흰색 → 아래 검정 그라데이션)
5. 미세 그레인 — `feTurbulence` + `mix-blend-mode:overlay` (px ≥ 96일 때만)

## 레이아웃 계약

- `.shell`은 grid areas `left | stage | right`. 1559px 이하에서 `"left stage" / "right right"`로 접히고 `body`가 세로 스크롤.
- 1180px 이하에서 `.stage`가 1열(아트 → 목업), 1024px 이하에서 `.shell`이 1열(스테이지 → 컨트롤 → 내보내기), 640px 이하에서 목업도 1열.
- `.well`은 정사각(`aspect-ratio:1`)이고 가이드 오버레이는 그 위에 절대 배치 — `80% SAFE` 원은 아트워크 영역과 거의 일치합니다.
- iOS 아이콘은 `width:min(40px,100%)` — 카드가 좁아져도 4개 열에서 넘치지 않습니다.

## 손볼 때 주의

- **도형을 바꾸면 `shapePath()` 하나만 고치세요.** 클립·배경·베벨 링이 모두 이 경로를 공유합니다.
- **`iconSVG`의 id는 접두사별로 유일해야** 합니다. 같은 화면에 여러 SVG가 있으므로 `prefix` 없이 호출하면 자동 uid가 붙고, 내보내기는 `'ico'`/`'ras'` 고정 접두사를 씁니다. 접두사가 겹치면 그라데이션이 서로를 덮어씁니다.
- **그레인은 `px >= 96`에서만** 켜집니다. 16px 탭에 feTurbulence를 걸면 비용만 쓰고 보이지 않습니다.
- **모노그램 PNG 일치**: 화면은 페이지의 Inter를, PNG 래스터는 `embedFont`로 SVG 안에 넣은 Inter 서브셋(SUBFONT, 약 22KB)을 씁니다. 내보내는 `favicon.svg`에는 폰트를 넣지 않으므로(코드 청결) 다른 기기에서 `Inter`가 없으면 시스템 폰트로 대체됩니다.
- **커스텀 SVG는 자동으로 스크립트·외부 참조를 제거**합니다. `fill`이 없는 도형은 래퍼의 `currentColor`를 상속합니다.
- `data-when="grad"`(스톱 2색·스왑)은 `bg !== 'solid'`일 때, `data-when="linear"`(각도)는 `linear`일 때만 보입니다. 새 배경을 추가하면 이 조건도 함께 손보세요.
- 스크린샷은 viewport 캡처를 사용하세요(`full_page`는 `dvh` 레이아웃을 왜곡합니다).

## 확장 아이디어

1. **`.ico` 멀티사이즈 내보내기** — 16/32/48 PNG를 ICO 컨테이너로 직접 조립(헤더 6바이트 + 엔트리 16바이트씩)해 `favicon.ico`까지 한 번에.
2. **ZIP 키트** — `CompressionStream('deflate-raw')`로 5개 파일을 묶어 "Download kit" 한 번에 받기.
3. **마스커블 템플릿** — Android `purpose:"maskable"`용으로 전경을 66% 세이프존에 자동 축소한 512 PNG를 추가 생성.
4. **이미지 배경** — `FileReader.readAsDataURL`로 사진을 배경에 깔고, 같은 클립·베벨·그레인 파이프라인으로 앱 아이콘화.
5. **다크/라이트 아이콘 쌍** — iOS 18 틴티드 아이콘처럼 두 상태를 동시에 편집하고 `prefers-color-scheme` 미디어와 함께 내보내기.
6. **URL 해시 공유** — `location.hash`에 압축 상태를 넣어 아이콘 링크 공유(Day 1 앱의 해시 저장 패턴).
7. **실제 픽셀 판독** — 16px 래스터를 canvas로 읽어 획 굵기·여백을 수치로 진단(현재는 WCAG 대비 근사만).
8. **프리셋 PNG 카드** — 저장 프리셋 목록을 SVG 썸네일 대신 실제 PNG로 구워 앱스토어 스타일 시트로 내보내기.
