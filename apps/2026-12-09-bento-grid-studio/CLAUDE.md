# CLAUDE.md — Bento Grid Studio

> Day 07 Daily App. 벤토 그리드 레이아웃을 카드 블록으로 조립하고 CSS · Tailwind · JSON으로 내보내는 단일 파일 스튜디오.
> 이 문서는 Claude Code로 이어서 확장할 때 필요한 구조 · 상태 모델 · 확장 지점을 정리한 것입니다.

## 실행

```bash
cd apps/2026-12-09-bento-grid-studio
python3 -m http.server 8000
# http://localhost:8000  (index.html 하나로 완결, 빌드 없음)
```

파일은 `index.html` 하나입니다. Inter(가변)와 JetBrains Mono는 base64 `@font-face`로 인라인되어 외부 요청이 없습니다. `preview.png`는 1600×1028 @2x 스크린샷입니다.

## 파일 구조

```
index.html
├─ <head>
│  ├─ 데이터 URI 폰트 2종
│  └─ <style>  ── 토큰 → 셸/패널 → 컨트롤 → 스테이지/프레임 → 캔버스 팔레트
│                 → 벤토/카드 아키타입 → 밀도 규칙 → 인스펙터 → 프리셋
│                 → 내보내기 → 드로어/토스트 → 반응형 셸
├─ <body>
│  ├─ .app > .topbar
│  ├─ .main
│  │  ├─ .rail-left   01 Grid & rhythm · 02 Canvas · 03 Studio
│  │  ├─ .stage-col   .stage-head(뷰포트/카드 추가) · .stage-scroll > .fit > .frame > .bento
│  │  │               · #inspector(선택 카드 편집 바)
│  │  └─ .rail-right  04 Presets · 05 Export
│  ├─ <footer class="statusbar">
│  ├─ <dialog id="codeDialog">  코드 드로어(탭 3 · 복사 · 다운로드)
│  └─ #toast
└─ <script>  ── IIFE 하나: 상수 → 상태 → 렌더 → 이벤트 → 부트
```

## 상태 모델

`state`는 IIFE 안의 단일 객체이고 DOM은 항상 여기서 파생됩니다.

```js
state = {
  theme: 'dark' | 'light',        // 스튜디오 셸 테마(캔버스와 무관)
  vp: 'desktop' | 'tablet' | 'mobile',
  canvas: 'ivory' | 'paper' | 'graphite' | 'night',
  cols: 3–6, gap: 8–32, rowH: 110–180, radius: 8–32, pad: 16–36,
  cards: [{ id, type, surface, span, row, content }],
  selected: id | null,
  presetId: id | null             // 내장/커스텀 프리셋 하이라이트
}
```

카드 모델:

```js
{ id: 'c1a2b3', type: 'kpi', surface: 'default' | 'invert' | 'tint' | 'outline',
  span: 1–cols, row: 1–3,
  content: { label, value, note, delta, icon?, items? } }
```

- `items`는 `status` 카드에서만 사용합니다: `[{ t, done }]`.
- `icon`은 `hero` 카드에서만 사용합니다: `bolt · grid · layers · spark · globe`.
- 저장 키: `bgs.v1.state`(220ms 디바운스), `bgs.v1.presets`(커스텀 스냅샷 배열), `bgs.v1.theme`. 모두 `try/catch`로 감싸 `file://`에서도 죽지 않습니다.
- 컬럼 수를 줄이면 모든 카드의 `span`을 `min(span, cols)`로 다시 조정합니다(`setCols`). 그리드에 없는 트랙을 span하면 가로 오버플로가 생기기 때문입니다.

## 렌더 파이프라인

| 함수 | 역할 |
| --- | --- |
| `renderAll()` | 캔버스 + 인스펙터 + 프리셋 + 메타 + 저장 |
| `renderCanvas()` | 프레임 변수(`--cols/--gap/--rowh/--radius/--cpad`) → 카드 HTML 재주입 → `fitFrame()` → `updateMeta()` → `invalidateCode()` |
| `cardHTML(card, cols, vp)` | 유효 span/row 계산(모바일 1 · 태블릿 2)과 클래스(`col-N`, `row-N`, `sf-*`, `is-sel`), `data-rows`/`data-cols` 부여 |
| `cardInner(card)` | 아키타입별 내부 마크업 |
| `fitFrame()` | 스테이지 폭에 맞춰 캔버스 논리 폭(모바일 390 · 태블릿 760 · 데스크톱 `max(폭,720)`)과 `scale`을 계산, `.fit` 높이를 스케일된 높이로 고정 |
| `updateMeta()` | 상단/스테이지/좌측 레일 수치, 슬라이더 필, 세그먼트 `aria-pressed` 동기화 |
| `renderInspector()` | 선택 카드의 타입·서피스 칩, 스팬 버튼, 순서/복제/삭제, 문구 4필드 |
| `renderPresets() / thumbHtml()` | 내장+커스텀 프리셋 목록과 미니 레이아웃 썸네일(`packLayout` 재사용) |

`packLayout(cards, cols)`은 CSS Grid의 row-major 자동 배치를 그대로 흉내 내는 점유 행렬 패커입니다. 실제 배치(CSS)와 메타의 `행 수`, 프리셋 썸네일이 모두 이 함수를 공유합니다. 카드 순서·스팬을 바꾸면 메타와 썸네일도 자동으로 맞습니다.

### 밀도 규칙 (중요)

카드 높이는 `grid-auto-rows`로 고정되어 있어 내용이 넘치면 `overflow:hidden`에 잘립니다. 그래서 두 겹의 안전장치가 있습니다.

1. **1행 카드 규칙** — `.frame:not([data-vp="mobile"]) .card[data-rows="1"][data-type="status"]` 처럼 데이터 속성으로 선택해 진행 바·보조 문구를 숨기거나 아이콘·글자를 줄입니다. 모바일 스택은 행 높이가 auto라 규칙에서 제외합니다.
2. **컨테이너 쿼리** — 카드가 `container-type:inline-size`이므로 `@container (max-width:190px)`, `(max-width:140px)`에서 값·헤드라인·태그 크기를 줄입니다. 5–6컬럼에서 카드가 좁아질 때 필요합니다.

새 아키타입을 추가하면 두 규칙 모두에 해당 타입의 축약 규칙을 추가하세요. `data-rows`, `data-cols`는 `cardHTML()`이 붙입니다.

### 반응형 미리보기

- `effCols()` — desktop은 `state.cols`, tablet은 `min(2, cols)`, mobile은 1.
- tablet은 `row ≤ 2`로 제한하고, mobile은 `grid-auto-rows:auto` + `min-height:var(--rowh)`로 스택합니다. 모바일에서는 `col-*`/`row-*` 클래스를 아예 붙이지 않습니다.
- 캔버스가 스테이지보다 넓으면 `fitFrame()`이 `transform:scale()`로 축소하고 `.fit` 높이를 보정합니다. `transform:none` 상태에서 높이를 재야 하므로 순서를 바꾸지 마세요(`wrap.height = auto` → `transform:none` → 폭 설정 → `offsetHeight`).

## 카드 아키타입

`TYPES` 객체가 이름·아이콘·기본 문구를 갖고, 마크업은 `cardInner()`의 `switch`에 있습니다.

| type | 구성 |
| --- | --- |
| `kpi` | eyebrow + 큰 값 + 증감 배지 + 보조 문구 + 스파크라인(1×1에서는 숨김) |
| `hero` | 아이콘 타일 + 헤드라인 + 서브카피 + CTA 필 |
| `chart` | 제목/값 + 증감 배지 + 9개 바 + 축 라벨 |
| `media` | 그라디언트 + 도트 패턴 위에 태그·제목·캡션 |
| `status` | 제목 + 체크리스트 + 진행 바(`items`에서 완료 수 계산) |
| `quote` | 인용 부호 + 세리프 인용문 + 아바타 이니셜 |

스파크라인(`sparkSvg`)과 바(`barsHtml`)는 카드 `id`를 시드로 쓰는 `rnd()`로 결정적으로 생성됩니다. 같은 카드는 새로고침해도 같은 모양입니다.

## 프리셋

`PRESETS`는 데이터입니다. `{ id, name, canvas, cols, gap, rowH, radius, pad, cards[] }` 형태이며 `applyPreset(id, silent)`이 카드에 새 `id`를 발급해 적용합니다. 카드 항목은 `{ type, span, row, surface, content }`만 갖습니다.

커스텀 프리셋은 `snapshot()`(토큰 + 카드)에 `id`·`name`을 붙여 `bgs.v1.presets`에 저장하고, 카드에는 `MY` 대신 `saved` 라벨과 삭제(×) 버튼이 붙습니다.

새 프리셋을 추가하려면 `PRESETS` 배열에 항목을 넣고, 카드 합계가 `cols × rows`에 맞게 배치되는지 `packLayout`으로 확인하세요(빈 칸이 생겨도 동작하지만 격자가 어긋나 보입니다).

## 내보내기 빌더

| 포맷 | 함수 | 비고 |
| --- | --- | --- |
| CSS + HTML | `buildCssHtml()` | `.bento` + `.bento-card` + 서피스 + 아키타입별 스타일 + `col-2…6`/`row-2…3` + 900px/560px 미디어 쿼리 |
| Tailwind | `buildTailwind()` | `grid-cols-N auto-rows-[Npx] gap-[Npx]` 래퍼, 카드별 `col-span-N row-span-N rounded-[…] p-[…]` arbitrary value, `max-md:`/`max-sm:` 반응형 |
| Layout JSON | `buildJson()` | 캔버스 메타 + grid 토큰 + breakpoints + 카드 데이터 |

- 색 혼합이 필요한 틴트/아웃라인은 `mixed(hex, over, amount)`로 미리 계산해 hex로 출력합니다(Tailwind arbitrary value에 `color-mix`를 넣지 않기 위해).
- 내보내는 HTML 본문은 `cardExportBody()`가 만들고, 앱 프리뷰의 마크업과 분리되어 있습니다. 프리뷰를 예쁘게 바꿔도 내보내기 코드는 의도적으로 단순한 시맨틱 마크업을 유지합니다.
- `codeCache`는 `invalidateCode()`(렌더 시)에서 비워집니다. 복사는 `navigator.clipboard` → `execCommand` 폴백, 다운로드는 Blob + `<a download>`입니다.

## 이벤트 · 단축키

- 캔버스: `#bento` 클릭 위임(`.card` 선택), `keydown` Enter/Space 선택, `#stageScroll` 빈 곳 클릭 시 선택 해제.
- 인스펙터: `data-typeset`, `data-surfaceset`, `data-span`, `data-rowspan`, `data-act`(left/right/dup/del/add) 클릭 위임 + `data-field` input.
  - 문구 입력 중에는 인스펙터를 다시 그리지 않고 캔버스만 갱신해 포커스를 유지합니다.
- 전역: `1–3` 뷰포트, `T` 테마, `E` 코드, `[` `]` 스팬, `←` `→` 순서, `Del` 삭제, `Esc` 해제. 입력 필드·드로어가 열려 있으면 무시합니다.
- `window.resize`에서 `fitFrame()` + `updateMeta()`.

## 디자인 시스템

- 셸: `html[data-theme=dark|light]`의 `--bg/--panel/--line/--ink/--accent` 토큰. 액센트는 라임 `#D7FF57`(다크) / 올리브 `#4E6B00`(라이트).
- 캔버스: `.frame[data-canvas=…]`가 `--cv-bg/card/ink/line/accent/accent-2/muted/ok/bad`를 정의하고, 카드·서피스·차트·미디어가 이 변수만 참조합니다. 그래서 캔버스 전환이 CSS 변수 교체만으로 끝납니다.
- 서피스: `.card.sf-invert / .sf-tint / .sf-outline`. 틴트는 `color-mix(in srgb, var(--cv-accent) 13%, var(--cv-card))`.
- 타이포: Inter(본문) + JetBrains Mono(수치·코드) + Georgia 계열 세리프(인용). 수치는 `tabular-nums`.

## QA

Playwright(Chromium)로 로컬 HTTP 서버를 띄워 검증했습니다.

```bash
python3 -m http.server 8000
# 다른 터미널에서 Playwright로 1600×1028 / 1024×900 / 390×844 확인
```

체크 항목: 가로 오버플로 0, 콘솔·페이지 에러 0, 외부 요청 0(`file://` 포함), 카드 선택·타입/서피스 변경·스팬·순서·복제·삭제·추가, 문구 편집 반영, 프리셋 적용/저장/삭제, 슬라이더 실시간 반영, 캔버스 전환, Desktop/Tablet/Mobile 프리뷰 리플로우, 코드 드로어 3탭·복사·다운로드, 테마 전환과 `localStorage` 복원, 6컬럼에서 `col-6` 동작.

스크린샷 재생성:

```python
page = browser.new_page(viewport={"width":1600,"height":1028}, device_scale_factor=2)
page.goto("http://localhost:8000/index.html"); page.wait_for_timeout(1000)
page.mouse.click(80, 700)   # 선택 해제
page.screenshot(path="preview.png")
```

## 확장 아이디어

- **드래그 앤 드롭 리사이즈** — `packLayout`의 점유 행렬을 그대로 드래그 검증에 쓰고, 드롭 시 `span/row`를 갱신. 카드 순서는 `cards` 배열 재배열로 끝납니다.
- **React/JSX 내보내기** — `buildCssHtml`의 카드 루프를 JSX 문자열로 바꾸고 `cards.map(...)` 컴포넌트를 출력.
- **이미지 업로드** — `FileReader`로 data URL을 만들어 `media` 카드 배경으로. 단일 파일 원칙상 base64가 커지므로 1600px 이하로 줄여 저장.
- **Undo / Redo** — `snapshot()`이 이미 직렬화 가능한 상태라 히스토리 스택(최대 50)과 `Cmd+Z`를 붙이기 쉽습니다.
- **아키타입 추가** — Table · Testimonial · Calendar · Logo strip. `TYPES` + `cardInner` + 밀도 규칙 + 내보내기 본문 네 곳만 손보면 됩니다.
- **브레이크포인트별 컬럼** — 태블릿/모바일 컬럼 수를 사용자가 지정(현재는 2/1 고정)하고 내보내기 미디어 쿼리에 반영.
- **URL 공유** — `location.hash`에 압축 상태(base64 JSON)를 넣어 프리셋 링크 공유.
- **PNG 내보내기** — `html2canvas` 없이 SVG `foreignObject`로 캔버스를 이미지화.
- **다중 선택 · 정렬 가이드** — Shift+클릭 다중 선택, 선택 카드 그룹 이동, 스냅 가이드.
- **테마 토큰 편집** — 캔버스 팔레트 4종 외에 액센트 색을 직접 고르고 `--cv-*`로 내보내기.

## 알려진 제약

- `color-mix()`와 컨테이너 쿼리를 사용합니다(Chrome 111+ / Safari 16.4+). 내보낸 CSS도 `color-mix()`를 포함합니다.
- 캔버스 fit은 `transform: scale()`이라 인쇄·PDF 캡처 시 축소 비율이 그대로 반영됩니다.
- 카드 문구는 인스펙터에서만 편집합니다(캔버스 인라인 편집 아님).
- 커스텀 프리셋은 브라우저 `localStorage`에만 저장됩니다(서버·계정 동기화 없음).
- 내보내기 코드의 반응형 규칙은 고정 브레이크포인트(900px · 560px)이며, 편집 중인 프리뷰 모드와는 독립적입니다.
