# CLAUDE.md — Frame Studio

스크린샷을 카드·macOS 창·iPhone 프레임에 감싸고 배경·캡션을 얹어 PNG 목업으로 내보내는 단일 파일 스튜디오.
이 문서는 Claude Code(또는 다른 도구)로 이어서 확장할 때의 지도입니다.

## 실행 / 구조

```bash
cd dailyapp/apps/2026-12-15-screenshot-frame-studio
python3 -m http.server 8000     # 또는 open index.html (file:// 동작)
```

```
2026-12-15-screenshot-frame-studio/
├── index.html   # 앱 전체 (HTML + CSS + JS + base64 폰트 2종)  ~217KB
├── README.md    # 사용자용 기능 설명
├── CLAUDE.md    # 이 문서
└── preview.png  # 대표 스크린샷 (3200×2056, DPR 2)
```

빌드 없음. `<style>` 2블록(첫 블록은 `@font-face`, 둘째는 앱 CSS)과 마지막 `<script>` 하나(IIFE 아님, 전역 함수)가 전부입니다.
디버깅 핸들: `window.__fs` (`state` getter, `buildSVG`, `compose`, `render`, `renderPNG`, `exportPNG`, `copyPNG`, `applyStyle`, `set(patch)`, `toast`).

## 화면 구조

```
.app
├── header.topbar            브랜드 · Day/캔버스/프레임 표시 · 테마 · Reset · Export PNG 2×
└── main.shell (grid: left | stage | right)
    ├── aside.rail.left      Source(샘플 6 + 업로드/붙여넣기) · Frame(+URL·Fill/Fit) · Canvas(비율) · Geometry(슬라이더 5) · Output · Shortcuts
    ├── section.stage        stage-head(크기/배율 pill) → #stageBox(점 격자) → .artboard(SVG) → stage-foot(단축키)
    └── aside.rail.right     Background(10 + 커스텀) · Caption · Style presets · Saved · Export · Spec
```

## 데이터 흐름 — 단일 출처

```
state  ──compose()──▶  { src, W, H, g:layout }
                              │
                        buildSVG(state, export?)
                              │
                 ┌────────────┴────────────┐
        #artboard.innerHTML          Blob → <img> → canvas → PNG
        (라이브 미리보기)                (내보내기 · 클립보드)
```

**화면과 내보내기는 같은 SVG 문자열**입니다. `buildSVG(s, true)`일 때만 `width/height` 속성과 `<style>`(폰트 base64 + 기본 규칙)이 붙습니다.
래스터 경로는 `svgToImage()` → `canvas.drawImage` → `canvas.toBlob` 뿐이라, 미리보기와 결과의 차이는 폰트 로딩 시점 외엔 없습니다.

## 주요 함수

| 함수 | 역할 |
| --- | --- |
| `sourceOf(s)` | 샘플(`SAMPLES[i].draw`) 또는 업로드 이미지(`{data,w,h}`)를 하나의 `src` 객체로 정규화 |
| `frameMetrics(id)` | 프레임별 크롬 비율 `{bezel, bar}` — **창 너비에 대한 비율**이라 어떤 크기에서도 같은 인상 |
| `frameFit(s, src)` | 내부 화면 비율. iPhone은 `PHONE_A = 414/896` 고정, 나머지는 이미지 비율 |
| `artboardSize(s, src)` | 비율 프리셋 또는 Auto(프레임 + 패딩 + 캡션을 그대로 감싼 크기) |
| `layout(s, src, W, H)` | 패딩·캡션·스케일을 반영해 프레임 창의 `winW/winH/x/y` 계산 |
| `capMetrics(s, W)` | 캡션 블록 높이·글자 크기(폭에 비례, `k = clamp(W/1600, .72, 1.15)`) — layout과 captionSVG가 공유 |
| `bgSVG(bg, W, H, id)` | solid / linear(각도→objectBoundingBox 좌표) / mesh(라디얼 4 + 베이스) / grid(28칸 격자 + 라디얼 하이라이트) |
| `captionSVG` | 배지 필 → 제목 → 부제목. 잉크는 `inkFor(bg)`가 배경 휘도로 자동 결정, 긴 글은 `clipText()`로 `…` |
| `frameGroup(s, src, g, id)` | 프레임 본체 + 콘텐츠 클립 + 그림자 필터 + 틸트 래퍼(+측면 슬래브) |
| `tiltMatrix(s, winW, winH)` | 직교 투영 어파인. `rotateY`는 가로 압축, `rotateX`는 세로 압축, 교차항이 세로 시어 |
| `renderPNG(mult)` | SVG → Image → Canvas → Blob (배율 1·2) |
| `persist/restore` | `localStorage['frameStudio.state']` = state(업로드는 샘플로 치환) + theme + saved |

## 좌표계 규칙

- **아트보드 단위 = 최종 PNG 픽셀(1×)**. 1600폭 캔버스에서 24px 라운드는 24px로 보입니다.
- 프레임 크롬(타이틀바·베젤)은 **창 너비 비율**이라 스케일·비율이 바뀌어도 비례가 유지됩니다.
- 캡션은 폭 비례 계수 `k`를 씁니다. Auto 캔버스는 1600 기준 `k`로 크기를 잡고 그대로 그립니다.
- iPhone 화면은 `innerW × innerW/PHONE_A`. 이미지는 `preserveAspectRatio="xMidYMid slice|meet"`.

## 샘플 목업 작성 규칙

`SAMPLES`의 각 `draw(p)`는 **자기 viewBox(예: 1440×900) 안에서** 완결된 SVG 문자열을 돌려줍니다.
`p`는 id 접두사 — 그라데이션 id가 스테이지/썸네일/내보내기에서 겹치지 않게 합니다(스테이지는 `'a'`, 썸네일은 `'t'+key`, 내보내기는 스테이지와 같은 `'a'`지만 별도 문서).

- `R(x,y,w,h,rx,fill,extra)` 사각형 · `C` 원 · `T(x,y,str,{size,w,fill,anchor,op,ls,mono})` 텍스트 · `PATH(d,{stroke,sw,fill,op})` 경로
- `mono:true`는 `class="m"`을 붙입니다(속성 `font-family`는 CSS 규칙에 밀리므로 금지).
- 글자는 넘칠 수 있으니 **열 단위로 `clipPath`를 먼저 걸고** 그리는 습관을 유지하세요(Inbox가 예시).
- 샘플은 화면 프레임의 크롬을 그리지 않습니다(창/폰 크롬은 `frameGroup` 담당).

## 확장 아이디어

1. **실제 스크린샷 자동 트리밍** — 업로드 이미지의 단색 여백을 잘라내 캔버스에 꽉 차게
2. **브라우저 프레임** — Chrome/Safari 탭바·주소창 스타일 추가 (macOS 창과 별개로)
3. **다중 장면** — 한 캔버스에 폰 2대·창 1개를 나란히 배치(레이아웃 템플릿)
4. **배경 이미지 업로드** — 메쉬 대신 사진 위에 프레임을 얹고 블러/스케일 조절
5. **워터마크·로고 슬롯** — 캡션 옆 작은 브랜드 마크
6. **SVG 내보내기** — PNG 대신 편집 가능한 SVG 파일(현재 문자열 그대로 저장)
7. **JPG·WebP 내보내기** — `canvas.toBlob(type)` 인자만 바꾸면 됨, 용량 절감
8. **프리셋 공유 링크** — state를 URL 해시(LZ 압축)로 직렬화해 링크로 주고받기
9. **3:2 · 21:9 · 스토리 1080×1920** 비율 추가 — `RATIOS` 배열에 한 줄 추가

## 주의사항

- **내보내기 폰트**: SVG를 `<img>`로 띄우면 문서 폰트가 상속되지 않습니다. `FONT_CSS`(= `<style id="fontface">`의 텍스트)를 export SVG의 `<style>`에 그대로 넣어 해결합니다. 폰트를 바꾸려면 그 한 곳만 고치세요.
- **CSS 스코프**: 스테이지 SVG에는 `<style>`을 넣지 않습니다(인라인 SVG의 `<style>`은 문서 전역). 기본 규칙은 앱 CSS의 `.arts text` / `.arts text.m`에 있고, export에서만 같은 규칙이 SVG 안에 들어갑니다.
- **id 접두사**: 그라데이션·클립 id는 반드시 `id` 인자를 거치세요. 같은 문서에 썸네일 6개가 함께 삽니다.
- **레일 높이**: 1600×1028에서 `.rail`의 `scrollHeight == clientHeight`(974)를 유지해야 합니다. 섹션을 추가하면 어딘가를 줄여야 하고, `updateHud()`는 매 프레임 불리므로 DOM 재생성(`renderSaved`)을 넣지 마세요.
- **성능**: 슬라이더는 `scheduleRender()`(rAF 1회)로 묶여 있습니다. 대시보드 샘플 기준 SVG ~1200 노드.
- **localStorage**: 이미지 data URL은 저장하지 않습니다(쿼터 보호). 저장 프리셋은 `src`를 뺀 스냅샷입니다.
