# CLAUDE.md — Shadow & Elevation Studio

> Day 06 Daily App. 하나의 광원에서 다층 `box-shadow`를 만들고 실제 UI에 적용해 보는 스튜디오.
> 이 문서는 PC에서 Claude Code로 이어서 확장할 때 필요한 구조 · 수식 · 확장 지점을 정리한 것입니다.

## 실행

```bash
cd apps/2026-12-08-shadow-elevation-lab
python3 -m http.server 8000
# http://localhost:8000  (index.html 하나로 완결, 빌드 없음)
```

파일은 `index.html` 하나입니다. 폰트(Inter 가변, JetBrains Mono)는 base64 `@font-face`로 인라인되어 외부 요청이 없습니다. `preview.png`는 1600×1028 @2x 스크린샷입니다.

## 파일 구조

```
index.html
├─ <head>
│  ├─ 데이터 URI 폰트 2종
│  └─ <style>  ── 디자인 토큰 → 셸/패널 → 다이얼 → 슬라이더 → 스테이지/프리뷰
│                 → 레이어 → 프리셋 → 내보내기 → 다이얼로그 → 반응형
├─ <body>
│  ├─ .app > .topbar
│  ├─ .main
│  │  ├─ .col-left   01 Light Source · 02 Shadow Tint · Shortcuts
│  │  ├─ .stage-col  컴포넌트 탭 · .stage-shell · 푸터 · 프리셋 레일
│  │  └─ .col-right  03 Shadow Stack · 04 Surface · 05 Export
│  ├─ <dialog id="codeDialog">   코드 드로어
│  ├─ <dialog id="saveDialog">   프리셋 이름 입력
│  └─ #toast / #status
└─ <script>  ── IIFE 하나. 상태 · 생성기 · 렌더 · 이벤트 · 내보내기 · 부트
```

## 상태 모델

`state`는 IIFE 안의 단일 객체입니다. DOM은 항상 여기서 파생됩니다.

```js
state = {
  theme: 'dark' | 'light',            // 스튜디오 셸 테마
  light: { angle, elevation, softness, ambient },  // 0–360, 0–100, 0–100, 0–100
  n: 1–6,                             // 링크 모드에서 목표 레이어 수
  tint: '#RRGGBB',                    // 그림자 기본 색
  component: 'card'|'toolbar'|'modal'|'button'|'input',
  grid: true,
  surface: { theme:'light'|'dark', tint:'#RRGGBB', strength:0–30, edge:true },
  layers: [{ on, x, y, blur, spread, alpha(0–100), color, role }],
  linked: true,                       // true면 광원 변경 → 스택 재생성
  presetId: 'soft-saas' | null
}
```

- `linked === false`(Manual)에는 광원을 움직여도 레이어가 그대로 남고, `#resyncBar`의 **Re-sync**가 `genStack`으로 되돌립니다.
- 레이어 추가/삭제는 링크 상태면 새 개수로 전체를 재생성하고, Manual이면 마지막 레이어를 복제/제거합니다.
- 서피스를 Light↔Dark로 바꾸면 **링크 상태일 때만** 알파가 0.7배로 다시 계산됩니다(다크에서 검은 덩어리 방지).

저장 키: `ses.v1.state`(220ms 디바운스), `ses.v1.presets`(커스텀 스냅샷 배열), `ses.v1.theme`. 모두 `try/catch`로 감싸 `file://`에서도 죽지 않습니다.

## 그림자 생성기 — `genStack(light, n, tint, scale = 1, surface = 'light')`

핵심은 이 함수 하나입니다. 프리셋 썸네일, 5단계 토큰, 내보내기 모두 같은 함수를 다른 `scale`로 호출합니다.

```js
H      = (elevation / 100) * 44 * scale            // 최대 44px
R      = (8 + H * 2.4) * (scale < 0.9 ? 0.62 + 0.38 * scale : 1)
softF  = 0.06 + (softness / 100) * 1.5             // 0이면 거의 칼날, 100이면 최대 확산
amb    = ambient / 100
total  = (0.4 + 0.26 * min(1, H / 44)) * (surface === 'dark' ? 0.7 : 1)

t      = i / (n - 1)
dist   = R * (0.02 + 1.3 * t^2.2) * (1 - 0.35 * amb)
blur   = R * (0.05 + 1.9 * t^2)   * softF * (1 + 0.25 * amb)
spread = -min(R * 0.34, 14) * t^2.3 * (1 - 0.5 * amb)
weight = 0.62 + 0.38 * sin(π * t^0.8)              // 가운데가 가장 진한 종 모양
alpha  = total * weight / Σweight * 100
x,y    = dist * (-sin θ, cos θ)                    // θ = angle(rad). 0° = 위에서 비춤 → 아래로
color  = mix(tint, #93A6C9, 0.22 * amb * t)        // 주변광은 살짝 푸르게
```

- `role`: i=0 `contact`, i=1 `key`, 나머지 `ambient` — UI 라벨에만 쓰입니다.
- `spread`의 상한(-14px)은 작은 요소(프리셋 썸네일 38px 타일)에서 그림자가 사라지는 것을 막기 위한 장치입니다. 큰 요소만 다룬다면 상한을 풀어도 됩니다.
- 눌린 상태는 `pressStack(layers)` — x/y/spread ×0.45, blur ×0.55, alpha ×0.82.

### 수식을 만질 때

| 원하는 변화 | 건드릴 상수 |
| --- | --- |
| 전체적으로 더 진하게 | `total`의 0.4 / 0.26 |
| 그림자가 더 멀리 | `dist`의 1.3, `R`의 2.4 |
| 더 부드럽게 | `softF`의 1.5, `blur`의 1.9 |
| 접촉부를 더 얇게 | `weight`의 0.62(첫 레이어), `spread` 계수 |
| 다크 서피스 대비 | `surface === 'dark' ? 0.7 : 1` |

## 렌더 파이프라인

| 함수 | 역할 |
| --- | --- |
| `renderAll()` | 컨트롤 동기화 + 다이얼 + 레이어 + 서피스 + 그림자 + 링크 + 테마 + 프리셋 + 저장 |
| `applyShadow()` | `--pv-shadow`, `--pv-shadow-press`, `--pv-edge`를 `#stageShell`에 설정. 빔 위치/불투명도, 푸터 문자열, HUD, 5단계 스케일, `codeCache` 무효화 |
| `renderScene()` | 컴포넌트 HTML 재주입. Button일 때만 press 이벤트 바인딩 |
| `renderLayers()` | 레이어 행/에디터 DOM. `openLayer` 인덱스로 아코디언 |
| `applySurface()` | `html[data-surface]`, `--sf-bg/card/well`(틴트 mix), 칩/HEX, 툴바 pressed |
| `renderDial()` | 핸들/빔/그림자 화살표 좌표, 중앙 글로우, `aria-valuetext` |
| `renderScale()` | 스테이지 오른쪽 `sm–2xl` 타일 5개 |
| `renderPresets()` | 내장 + 커스텀 카드, 썸네일은 `genStack`으로 실제 그림자 렌더 |
| `syncControls()` | 슬라이더 값/필(`--p`)/Ambient·Key 미터 |
| `updateLinkUI()` | Linked/Manual 필, Re-sync 배너 |

프리뷰의 모든 표면은 `.surface-el`이며 `box-shadow: var(--pv-shadow), var(--pv-edge)`를 씁니다. **그림자 변경 시 DOM을 다시 그리지 않고 CSS 변수만 갱신**하므로 슬라이더 드래그가 가볍습니다.

## 컴포넌트 템플릿

`templates = { card, toolbar, modal, button, input }` — 각각 문자열을 반환합니다. `renderScene()`이 `templates[state.component]()` + `.scene-note`를 넣습니다. 새 컴포넌트를 추가하려면:

1. `templates`에 함수 추가 (`.surface-el` 클래스를 그림자 받을 요소에),
2. `NOTE`에 캡션 추가,
3. `.comp-tabs`에 버튼(`data-comp`)과 필요하면 단축키 배열(`comps`) 수정,
4. 상태 복원 허용 목록(`loadState`의 `includes`)에 이름 추가.

## 프리셋

`PRESETS`는 데이터입니다. 대부분은 `{light, n, tint, surface, component}`만 갖고 로드 시 `genStack`으로 생성됩니다. **Neo-brutal만 예외**로 `layers` 배열과 `linked:false`를 직접 갖습니다(블러 0의 하드 오프셋 그림자).

커스텀 프리셋은 현재 상태 스냅샷(`light`, `layers`, `surface*`, `component`, `linked`)을 `ses.v1.presets`에 저장합니다. 카드에는 `MY` 배지와 호버 시 삭제(×) 버튼이 붙습니다.

## 내보내기 빌더

| 포맷 | 함수 | 비고 |
| --- | --- | --- |
| CSS | `buildCSS()` | 현재 스택 + `:active`(pressStack) |
| Variables | `buildVars()` | `TOKENS` 스케일 0.35/0.62/1/1.6/2.4 → `--shadow-sm…2xl` |
| Tailwind | `buildTailwind()` | v3 arbitrary value(공백→`_`), v4 `@theme` |
| Tokens JSON | `buildJSON()` | base + 5단계, light/surface 메타 포함 |

`codeCache`는 `applyShadow()`에서 비워집니다. 복사는 `navigator.clipboard` → `execCommand` 폴백, 다운로드는 Blob + `<a download>`.

## 이벤트 · 단축키

- 다이얼: `pointerdown/move/up` + `setPointerCapture`, 화살표/PageUp/Down/Home/End.
- 레이어 리스트: 클릭 위임(`data-act="toggle|open|reset"`), `input` 위임(`data-act="edit|color"`). 편집 중에는 리스트를 다시 그리지 않고 행 값만 갱신합니다.
- 전역: `T` 테마, `G` 그리드, `1–5` 컴포넌트, `E` 코드. 입력 필드/다이얼로그가 열려 있으면 무시.
- 표면 전환은 문서 클릭 위임(`[data-surface-set]`)으로 툴바·패널 두 곳을 한 번에 처리합니다.

## 디자인 시스템

- 셸: `html[data-theme=dark|light]`의 `--bg/--panel/--line/--ink/--accent` 토큰. 액센트는 앰버 `#F3B27B`(다크) / 번트 오렌지 `#B86433`(라이트).
- 서피스: `html[data-surface=light|dark]`의 `--sf-bg/card/ink/line/dot/accent`. 카드·모달·툴바는 모두 이 변수만 참조하므로 테마 전환이 즉시 반영됩니다.
- 타이포: Inter(본문) + JetBrains Mono(수치·코드). 숫자는 `tabular-nums`.
- 반경: 6/9/12/16/22px. 1px 보더와 `inset 0 1px 0 rgba(255,255,255,.04)` 하이라이트로 정교한 셸 느낌.

## QA

검증은 Playwright(Chromium)로 로컬 HTTP 서버를 띄워 진행했습니다.

```bash
LD_LIBRARY_PATH=/workspace/.tmp/sysroot/usr/lib/x86_64-linux-gnu \
TMPDIR=/workspace/.tmp python3 qa.py
```

체크 항목: 1600×1028 / 1024×900 / 390×844 가로 오버플로 0, 콘솔·페이지 에러 0, 외부 요청 0, 다이얼 드래그·키보드, 레이어 토글·편집·추가·삭제·Re-sync, 컴포넌트 5종, Light/Dark 서피스, 스튜디오 테마, 프리셋 적용·저장·불러오기·삭제, 클립보드 복사, 코드 드로어 탭, `localStorage` 복원.

스크린샷 재생성:

```python
page = browser.new_page(viewport={"width":1600,"height":1028}, device_scale_factor=2)
page.goto("http://localhost:8000/index.html"); page.wait_for_timeout(600)
page.screenshot(path="preview.png")
```

## 확장 아이디어

- **Inset / ring 레이어** — 레이어 타입에 `inset` 추가, 엣지 라이트·눌린 입력창을 데이터로 표현.
- **두 번째 광원** — 키 라이트 + 림 라이트(색·각도 별도)로 스택을 2패스 합성. `genStack`을 두 번 호출해 레이어를 이어 붙이면 됩니다.
- **요소 크기 인지** — `spread` 상한을 프리뷰 요소의 실제 크기에서 계산해 작은 버튼에서도 자연스럽게.
- **URL 공유** — `location.hash`에 압축 상태(base64 JSON)를 넣어 프리셋 링크 공유.
- **PNG/클립보드 카드 내보내기** — `html2canvas` 없이 SVG `foreignObject`로 카드+그림자를 이미지화.
- **OKLCH 틴트** — 색상환 대신 OKLCH에서 밝기만 낮춘 그림자 색을 자동 생성.
- **프리셋 가져오기/내보내기** — JSON 파일로 팀과 공유, `design-tokens.json`과 왕복.
- **Undo/Redo** — 상태 스냅샷 히스토리(최대 50)와 `Cmd+Z`.
- **실제 페이지 프리뷰** — 컴포넌트 대신 미니 대시보드/랜딩 템플릿을 넣어 여러 표면에서 동시에 확인.

## 알려진 제약

- 그림자는 CSS `box-shadow`만 다룹니다(`filter: drop-shadow` 아님). 불투명 배경 요소에 최적화되어 있습니다.
- 다크 서피스에서는 알파를 0.7배로 줄이지만, 서피스 자체가 밝아지는 Material식 elevation tint는 넣지 않았습니다(04 Surface의 틴트로 수동 조절).
- 커스텀 프리셋은 브라우저 `localStorage`에만 저장됩니다(서버·계정 동기화 없음).
- `color-mix()`를 사용하므로 Chrome 111+/Safari 16.4+가 필요합니다. 이전 브라우저에서는 일부 테두리·배경 색이 덜 예쁘게 보일 수 있습니다.
