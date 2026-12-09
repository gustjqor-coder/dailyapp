# CLAUDE.md — Mesh & Grain Backdrop Studio

이 폴더는 **하루 하나씩 만드는 미니 웹앱(Daily App) Day 08**입니다.
Claude Code로 이어서 확장할 때 필요한 구조·상태 모델·확장 아이디어를 정리했습니다.

## 실행 / 확인

```bash
open index.html                          # file:// 로 바로 동작 (외부 요청 0)
python3 -m http.server 8000              # 로컬 서버로 열 때
```

빌드 도구·패키지 없음. `index.html` 한 파일이 전부입니다(약 195KB, 폰트 base64 포함).
수정 후 브라우저 새로고침만 하면 됩니다. 상태는 `localStorage["mesh-grain-studio-v1"]`에 있습니다.

## 파일 구조

```
index.html
├── <style>   : 디자인 토큰, 3열 스튜디오 셸, 컨트롤/스테이지/레일, 반응형 3단
├── <body>    : header.topbar · aside.controls · section.stage · aside.rail · #toast · #defs(SVG 필터)
└── <script>  : 모델 → 렌더 → 이벤트 → 내보내기 (IIFE, 전역은 window.__studio 뿐)
```

`window.__studio` — 콘솔/스크립트에서 쓰는 검증용 API

```js
__studio.state            // 현재 상태 스냅샷(깊은 복사)
__studio.set({base:'#123456'})
__studio.applyPreset('matcha-mist')
__studio.shuffle()  __studio.setRatio('9:16')  __studio.toggleTheme()  __studio.toggleHandles()
__studio.code()           // 현재 탭의 내보내기 문자열 (genCSS / genSVG / genJSON)
__studio.exportPNG(2)     // 오프스크린 렌더 → 다운로드
__studio.size()           // 현재 캔버스 픽셀 크기 {w,h}
__studio.savePreset('이름')  __studio.removeCustom(id)  __studio.custom()
```

## 상태 모델

```js
state = {
  base: '#07131d',              // 베이스 배경색 (#RRGGBB, 대문자 정규화)
  blend: 'screen',              // 'normal' | 'screen' | 'multiply' | 'soft-light'
  blur: 26,                     // 0–120 (1440px 기준 px)
  vignette: 44,                 // 0–100 (%)
  ratio: '16:9',                // '16:9' | '1:1' | '9:16' | '4:3'
  grain: { amount: 16, size: 'fine', mono: true, seed: 4021 },
  nodes: [                      // 4–6개
    { x: 26, y: 22, size: 92, alpha: 90, color: '#4F7BFF' }, …
  ]
}
```

- `x, y` : 캔버스 대비 **%** (0–100)
- `size` : 캔버스 **짧은 변 대비 %** → 노드 지름 = `size/100 × min(w,h)`
- `alpha` : 0–100
- `grain.size` : `fine | medium | coarse` → `GRAIN_FREQ`(feTurbulence baseFrequency)와 `GRAIN_TILE`(data-URI 타일 크기)을 결정
- `grain.seed` : 모든 렌더 경로가 공유하는 결정적 시드 → 같은 값이면 같은 그림
- `normalize()`가 모든 진입점(로드·프리셋 적용·`set`)의 단일 검증 지점입니다. 새 필드는 여기와 `defaultState()`에 함께 추가하세요.

`ui`(별도 객체, state와 분리): `tab`, `selected`, `showHandles`, `theme` — 저장은 되지만 프리셋에는 포함되지 않습니다.

## 렌더 파이프라인

```
base 색 div.background
  → div.mesh (filter: blur)   : 노드별 div.blob (mix-blend-mode, radial-gradient)
  → div.grain                 : SVG feTurbulence 필터 + overlay + opacity
  → div.vignette              : radial-gradient 검정
  → div.handles               : 노드 핸들(포인터 드래그)
```

핵심 함수

| 함수 | 역할 |
| --- | --- |
| `fit()` | 스테이지 → 캔버스 픽셀 크기 계산(비율 유지). 900px 이하에서는 CSS가 담당 |
| `renderCanvas()` | 블롭·비네트·그레인 다시 그리기 + `syncMeta()` |
| `renderNodeList()` | 왼쪽 노드 아코디언 DOM 재생성 (선택 노드만 슬라이더 노출) |
| `blobGradient(n)` | `BLOB_STOPS` 5단 페이드아웃 — 라이브·CSS·SVG·PNG가 같은 스톱을 공유 |
| `syncGrainFilter()` | `#defs`에 feTurbulence 필터를 다시 써서 시드·입자·모노 반영 |
| `genCSS/genSVG/genJSON` | 내보내기 문자열 생성 (내보내기 해상도는 `refSize()`) |
| `exportPNG(scale)` | 메쉬 → 블러 → 노이즈 → 비네트 순서로 오프스크린 Canvas2D 렌더 |

**블렌드 일관성**: 라이브는 `mix-blend-mode`, CSS는 `background-blend-mode`, PNG는 `globalCompositeOperation`, SVG는 `style="mix-blend-mode"`. 한쪽만 바꾸면 미리보기와 결과가 달라지므로 네 곳을 함께 고쳐야 합니다.

**블러 순서 주의**: 블러는 `.mesh`에만 걸고 그레인은 그 위 레이어에 둡니다. 메쉬 전체에 `filter: blur()`를 걸면 입자까지 뭉개집니다.

## 확장 아이디어

1. **노드별 블렌드** — `state.nodes[i].blend`를 추가해 노드마다 Screen/Multiply를 섞기 (CSS는 `background-blend-mode` 배열로 그대로 대응)
2. **곡선형 그레인 마스크** — 비네트 대신 방사형 마스크로 그레인 강도를 중앙/외곽에서 다르게
3. **애니메이션 프리셋** — 노드 좌표를 `@keyframes`로 흔들어 "살아있는 메쉬" CSS 내보내기 (JSON에 `motion` 블록 추가)
4. **Tailwind 내보내기** — `bg-[radial-gradient(...)]` arbitrary value + `before:` 그레인 유틸리티
5. **URL 해시 공유** — Day 1(Swatch & Contrast Lab)처럼 상태를 해시에 압축해 링크 공유
6. **이미지 위에 얹기** — 업로드한 이미지에 `mix-blend-mode: soft-light`로 메쉬를 입혀 톤 그레이딩
7. **노드 자동 배치** — 클릭한 지점 주변에 조화 팔레트 노드 3개를 한 번에 배치하는 "스포이드 브러시"
8. **SVG 그레인 타일 크기 조절** — `GRAIN_TILE`을 UI로 노출해 인쇄용 굵은 그레인 만들기
9. **프리셋 가져오기/내보내기** — JSON 파일로 주고받아 팀 디자인 토큰과 함께 관리
10. **접근성 모드** — `prefers-reduced-transparency`에서 그레인·블러를 자동으로 낮추기

## 손보면 좋은 곳

- `pre.code`의 CSS data-URI가 길어 가로 스크롤이 생깁니다. 필요하면 `white-space: pre-wrap; word-break: break-all`로 바꾸세요(복사 문자열은 그대로 유지).
- PNG 2×(3200×1800)는 필름 그레인 때문에 파일이 10MB 안팎입니다. 배포용이면 노이즈를 8비트 양자화하거나 1× 기본값으로 바꾸는 것을 권합니다.
- 프리셋 썸네일은 매번 CSS 문자열로 그립니다. 프리셋이 수십 개로 늘면 오프스크린 캔버스 썸네일 캐시가 유리합니다.
