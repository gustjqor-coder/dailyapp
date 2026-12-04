# CLAUDE.md — Motion & Spring Lab 이어서 개발하기

이 문서는 Claude Code(또는 다른 편집자)가 이 앱을 이어서 키울 때 필요한 구조와 계산식을 정리한 것입니다.
앱은 **단일 `index.html`** 입니다. 빌드 도구도, 런타임 의존성도 없습니다.

```bash
cd apps/2026-12-05-motion-spring-lab
python3 -m http.server 8000     # http://localhost:8000
```

> `file://`로 열어도 됩니다. 다만 클립보드는 브라우저 정책상 `http://localhost`에서 더 안정적으로 동작합니다.

---

## 1. 파일 구조

```
2026-12-05-motion-spring-lab/
├── index.html   # 앱 전체 (CSS + 마크업 + JS, 약 149KB — Inter latin 서브셋 base64 포함)
├── preview.png  # 대표 상태 스크린샷 (1600×1028 @2x)
├── README.md    # 사용자용 소개
└── CLAUDE.md    # 이 문서
```

### index.html 안의 순서

| 위치 | 내용 |
| --- | --- |
| `<style>` 1–120행 | `@font-face` (Inter latin, base64), 디자인 토큰(`:root`, `[data-theme]`, `[data-mode]`) |
| ~120–560행 | 레이아웃: 상단바 → 3열 벤치(`.lab` = `.col-ease` / `.col-stage` / `.col-out`) → 푸터 |
| ~560–760행 | 스테이지: `.hero`, `.map`, `.tiles`(4개 카드), 프리셋, 코드 패널, 반응형 |
| 이후 `<body>` | 마크업. 좌측 패널은 `#bezierPane` / `#springPane` 두 개를 `hidden`으로 토글 |
| `<script>` | IIFE 하나. 아래 섹션 순서대로 |

### JS 섹션 지도

```
math          makeBezier, makeSpring, rebuild, sampleStops, cssLinear, timing
dom           $, el (모든 노드 참조), svgEl / setText / setAttr 헬퍼
graphs        bezierView / renderBezier, springView / springPath / renderSpring, renderMap, renderRail
panels        renderMode, renderControls, renderPresets, miniPath, applyPreset
export        codeParts, buildCode, highlight, renderCode
frame         cycle, renderFrame, setInd
clock         engine, startPlayback, pause, step, advanceCycle, updateTabs, movePill
renderAll     위 렌더 함수 묶음
interaction   모드 전환, 슬라이더, 핸들 드래그, 재생/스크럽, 타일, 코드 탭, 테마, 복사, 키보드
boot          테마·상태 복원 → rebuild() → renderAll() → renderFrame(0)
```

---

## 2. 상태 모델

`state` 객체 하나가 전부입니다. 변경 즉시 `localStorage['motion-spring-lab-v1']`에 저장됩니다.

```js
state = {
  mode: 'spring' | 'bezier',
  bezier: [x1, y1, x2, y2],          // 0–1 (y는 -1–2 허용)
  spring: { k: 380, c: 30, m: 1 },   // stiffness, damping, mass
  duration: 480,                     // ms — bezier 모드에서만 사용
  delay: 0,                          // ms — 두 모드 공통
  preset: 'apple-spring' | '',       // '' = 커스텀 (슬라이더/드래그 시 초기화)
  theme: 'dark' | 'light',
  loop: true,
  ghost: true,
  codeTab: 'css' | 'keyframes' | 'tailwind',
  pill: 0 | 1 | 2,                   // 현재 활성 탭
  pillFrom, pillTarget               // 인디케이터 보간용 (런타임)
}
```

파생 값은 `curve` 하나에 모입니다.

```js
curve = {
  ease(t01),        // 0–1 진행률 → 진행값 (1을 넘을 수 있음 = 오버슈트)
  settle,           // ms, 스프링은 자동 / 베지어는 state.duration
  zeta,             // 감쇠비 (베지어에서는 null)
  overshoot,        // 0–1 (예: 0.023 = 2.3%)
  minValue, maxValue,
  linear,           // CSS linear(...) 문자열 (40스톱)
  f(t)              // 스프링만: 초 단위 시간 → 위치
}
```

`timing()` → `{ dur, delay }`. 스프링에서 `duration` 슬라이더는 비활성이고 `settle`을 씁니다.

---

## 3. 수식

### 3-1. Cubic-bezier

`(0,0) → (x1,y1) → (x2,y2) → (1,1)`의 x를 시간으로 보고 y를 풉니다.
`makeBezier(x1,y1,x2,y2)`는 Newton–Raphson 6회 후, 수렴하지 않으면 이분법 24회로 x에 대응하는 u를 찾습니다.

### 3-2. 스프링 — 해석해

목표 1, 초기 위치 0, 초기 속도 0인 감쇠 조화 진동자입니다. `w0 = √(k/m)`, `ζ = c / (2√(mk))`.

```
ζ < 1   wd = w0√(1-ζ²)
        x(t) = 1 - e^(-ζw0t) · [cos(wd·t) + (ζw0/wd)·sin(wd·t)]
ζ = 1   x(t) = 1 - e^(-w0t) · (1 + w0·t)
ζ > 1   s = √(ζ²-1), r1 = -w0(ζ-s), r2 = -w0(ζ+s)
        x(t) = 1 + (r2·e^(r1t) - r1·e^(r2t)) / (r1 - r2)
```

**정착 시간**: 2ms 간격으로 6초까지 훑어 `|x-1| > 0.0015`인 마지막 시각 + 20ms를 10ms 단위로 올림, 120–5000ms로 클램프. 이 값이 CSS duration이 됩니다.

**linear() 변환**: 정착 구간을 40등분해 `linear(0, x₁ 2.56%, …, 1)`을 만듭니다. 값은 소수 3자리, 퍼센트는 1자리. 오버슈트 때문에 1을 넘는 값이 그대로 들어갑니다(정상).

### 3-3. 프리뷰 재생

`renderFrame(elapsed)`가 유일한 프레임 렌더러입니다. `raw = (elapsed - delay) / dur`를 0–1로 자른 뒤:

- 히어로 토큰 · 탭 인디케이터 · 그래프 플레이헤드는 `curve.ease(raw)`를 그대로 사용 (단조 증가)
- 카드/시트/버튼은 `cycle(raw, ease, inEnd, outStart)`로 **들어갔다 나오는** 사이클을 만듭니다:

```js
cycle(raw, ease, inEnd, outStart)
  raw <= inEnd      → ease(raw / inEnd)          // 진입
  raw <  outStart   → 1                          // 유지
  else              → 1 - ease((raw-outStart)/(1-outStart))  // 복귀
```

고스트는 같은 함수에 `linear`(항등)를 넣어 비교합니다.

---

## 4. 손대기 좋은 지점

| 바꾸고 싶은 것 | 위치 |
| --- | --- |
| 강조색 (라임/인디고) | `.tmp` 아님, `index.html`의 `:root` / `[data-mode="bezier"]` / `[data-theme="light"]` 토큰 |
| 프리셋 추가 | `PRESETS` 배열 (id, name, model, 값, note) — 미니 그래프는 자동 생성 |
| 컴포넌트 추가 | `.tiles`에 `<article class="tile">` 추가 → `el`에 노드 등록 → `renderFrame`에 변환 한 줄 |
| 내보내기 코드 형식 | `buildCode()`의 `state.codeTab` 분기 |
| 스프링 수치 범위 | `#kRange` / `#cRange` / `#mRange`의 min/max, `makeSpring`의 클램프 |
| 폰트 교체 | `<style>` 맨 위 `@font-face`의 base64만 바꾸면 됩니다 (서브셋 woff2) |

---

## 5. 디버그 · 자동화 훅

```js
window.__lab.state              // 현재 상태 (읽기/쓰기)
window.__lab.seek(0.36)         // 특정 프레임으로 이동 (재생 정지)
window.__lab.play() / pause()
window.__lab.setMode('bezier')  // 모드 전환 + 전체 리렌더
window.__lab.rebuild()          // curve 재계산
window.__lab.renderAll()
```

스크린샷 자동화는 `__lab.seek(0.36)`으로 대표 프레임을 잡으면 애니메이션 타이밍에 의존하지 않습니다.
`prefers-reduced-motion` 환경에서는 자동 재생을 끄는 것을 권장합니다(현재는 수동 재생만 있음).

---

## 6. 다음 확장 아이디어

1. **중단 가능한 JS 스프링** — 지금 프리뷰는 시간 기반 진행률입니다. 요소별로 위치·속도를 들고 매 프레임 적분하면 드래그 중 놓아도 속도를 이어받는 "진짜" 스프링이 됩니다. `renderFrame`의 `cycle()`을 요소별 시뮬레이터로 바꾸는 작업.
2. **스태거 · 시퀀스 빌더** — 카드 3–6장을 추가하고 각 요소에 `delay = index * step`을 주어 cascade를 만들고, `transition-delay` / `animation-delay` 코드를 함께 내보냅니다.
3. **공유 링크 + 이미지 내보내기** — 상태를 `location.hash`에 인코딩해 프리셋 링크로 공유하고, `canvas`로 SVG 그래프를 PNG로 저장하는 버튼.
4. **플랫폼별 코드 탭** — Framer Motion `transition={{ type:'spring', stiffness, damping, mass }}`, React Native Reanimated `withSpring`, SwiftUI `.spring(response:dampingFraction:)`. `codeParts()`와 `buildCode()`에 탭만 추가하면 됩니다.
5. **실제 DOM 붙여넣기 검사** — 사용자가 HTML 스니펫을 넣으면 그 요소에 현재 곡선을 적용해 재생하는 "test on your markup" 패널.

---

## 7. 검증 체크리스트 (커밋 전)

- [ ] 콘솔 에러 0 — `page.on('pageerror')`
- [ ] 1600×1028 / 1024×900 / 390×844에서 `scrollWidth === innerWidth`
- [ ] 모드 전환 후 `#bezierPane` / `#springPane` 토글과 duration 비활성 상태
- [ ] 핸들 드래그로 `state.bezier`가 바뀌고 readout이 따라오는지
- [ ] 프리셋 클릭 → `k/c/m` · `ζ` · 정착 시간 갱신
- [ ] 세 코드 탭의 텍스트가 서로 다르고 COPY 토스트가 뜨는지
- [ ] PLAY 후 `#cardEl`의 transform이 변하고 라벨이 PAUSE가 되는지
- [ ] 스크럽 후 상태 텍스트(LIFTED/OPEN/PRESSED)가 맞는지
- [ ] 새로고침 후 테마·모드·프리셋 유지
