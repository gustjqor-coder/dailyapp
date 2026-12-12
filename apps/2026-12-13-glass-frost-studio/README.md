# Glass & Frost Studio — glassmorphism surface craft

글래스모피즘(Glassmorphism) UI 표면을 **배경 위에서 직접 조율하고 그대로 내보내는 스튜디오**입니다.
백드롭 블러·채도·밝기, 틴트 컬러와 불투명도, 스페큘러 보더(상단/좌측 광원), 이너 글로우, 라운드, 미세 그레인을
정밀 슬라이더로 맞춘 뒤, 실제 플로팅 내비게이션 바 · KPI 위젯 · 미디어/패스 카드 · 알림 토스트 · 독 위에서 확인합니다.
마음에 드는 표면은 CSS · Tailwind · JSX · JSON 토큰으로 한 번에 복사하거나 `.css` 파일로 내려받습니다.

`index.html` 하나로 동작합니다 — 외부 CDN·폰트·이미지 요청 0, `file://`에서 바로 열립니다.

## 실행

```bash
cd dailyapp/apps/2026-12-13-glass-frost-studio
open index.html            # 또는 python3 -m http.server 8000
```

## 배경 씬 5종

| # | 씬 | 분위기 | 이런 표면을 시험할 때 |
| --- | --- | --- | --- |
| 01 | **Vision Halo** | 따뜻한 주광 + 라일락·복숭아 메쉬, 밝은 캔버스 | 밝은 배경에서 화이트 틴트(비전OS 계열) 글래스 |
| 02 | **Frosted Dark** | 짙은 차콜 + 시원한 림 라이트 | 다크 UI 위 프로스티드 패널 |
| 03 | **Editorial Cream** | 아이보리 종이, 64px 그리드, 세리프 헤드라인 | 지면·매거진 레이아웃 위 벨럼(vellum) 글래스 |
| 04 | **Neon Mesh** | 마젠타·시안·바이올렛 메쉬 | 채도 높은 배경에서 블러·채도 조합 |
| 05 | **Aurora** | 밤하늘 위 청록 리본 | 저채도·저명도 배경에서 틴트와 대비 |

각 씬은 배경 그라데이션 + 소프트 오브 + 크리스프 도형(원판·링·대각 스트라이프) + 포스터 타이포로 구성됩니다.
카드 뒤로 지나가는 도형의 **경계가 흐려지는 정도**가 블러의 체감 기준입니다.

## 글래스 프리셋 7종

| 프리셋 | 값 요약 | 용도 |
| --- | --- | --- |
| **visionOS Frost** | blur 30px · white 18% · border 1.3px/74% | 밝은 배경 기본값 |
| **Smoked Slate** | blur 18px · ink 34% · brightness 82% | 다크 대시보드 패널 |
| **Cream Vellum** | blur 12px · cream 44% · brightness 112% | 종이 질감 카드 |
| **Specular Chrome** | blur 6px · tint 6% · border 2.4px/92% | 유리처럼 또렷한 하드 림 |
| **Frosted Milk** | blur 44px · white 26% | 콘텐츠 가림이 강한 헤비 프로스트 |
| **Neon Rim** | blur 16px · violet 20% · saturate 210% | 네온 배경 위 바이올렛 헤이즈 |
| **Bare Clear** | blur 2px · tint 0% | “그냥 투명” 기준선 비교용 |

프리셋을 누르면 값이 즉시 적용되고, 슬라이더를 하나라도 움직이면 `custom`으로 표시가 바뀝니다.

## 표면 컨트롤

- **Blur** 0–60px · **Saturation** 60–260% · **Brightness** 60–160% → `backdrop-filter`
- **Tint color** 컬러 피커 + HEX 입력, **Tint opacity** 0–80% → 160deg 2단 틴트 그라데이션
- **Border width** 0–3px, **Border light** 0–100% → 스페큘러 보더 두께·광량
- **Light angle** 0–360° → 보더 하이라이트와 상단 시엔(sheen)의 광원 방향을 함께 회전
- **Inner glow** 0–100 → 상단 1px 하이라이트 + 내부 확산광 + 앰비언트 그림자
- **Radius** 0–48px · **Surface noise** 0–100 → feTurbulence 그레인 오버레이(overlay 블렌드)

`Shuffle`은 “취향 범위 안에서” 값을 무작위로 조합하고, `Reset`은 현재 씬을 유지한 채 기본 표면값으로 돌립니다.

## 라이브 프리뷰

760×640 디자인 캔버스에 실제 제품 UI 6종이 떠 있습니다.
**내비게이션 바 · KPI 위젯(스파크 바 12개) · 미디어/패스 카드 · 알림 토스트 · 버튼/배지 칩 · 플로팅 독**.
카드를 **드래그**하면 캔버스 안에서 자유롭게 옮길 수 있어(경계 클램프), 배경의 타이포와 도형이 블러 뒤로 비치는 정도를 직접 확인할 수 있습니다.
`Reset layout`은 카드 위치를 처음 자리로 되돌리고, `Background`·`Grid` 토글로 배경 요소와 12컬럼/10행 그리드를 켜고 끕니다.

작은 화면(≤639px)에서는 캔버스가 **세로 스택 레이아웃**으로 바뀌어 카드가 1열로 쌓이고, 글자는 실제 크기로 읽힙니다.

## 내보내기

| 탭 | 내용 |
| --- | --- |
| **CSS** | `.glass` + `.glass::before`(마스크 합성 스페큘러 보더) + `.glass::after`(그레인) 3블록 |
| **Tailwind** | `backdrop-blur-[30px]` 등 유틸리티 클래스 + 시엔 span, 보더/그레인은 CSS 탭 참조 안내 |
| **JSX** | 인라인 스타일만으로 완결되는 `<GlassSurface>` 컴포넌트 |
| **JSON** | `glass-frost/v1` 토큰(수치 + 계산된 CSS 문자열) |

`Copy`는 활성 탭을 클립보드로 보내고(권한이 막히면 코드 선택 안내), `.css` 버튼은 `glass-frost-{scene}.css`로 내려받습니다.
내보내기 코드는 미리보기와 **같은 계산 함수**(`surfaceParts()`)에서 만들어지므로 화면과 결과가 어긋나지 않습니다.

## 내 프리셋

이름을 넣고 `Save`하면 현재 표면값(씬 제외)이 `localStorage`에 저장됩니다. 목록에서 `Apply` · `×`(삭제)로 관리하고,
새로고침해도 유지됩니다. 씬·테마·탭·카드 위치도 함께 복원됩니다.

## 가독성 추정

패널의 수치는 **근사치**입니다. 씬의 기준 배경색 위에 틴트·밝기·시엔을 합성한 표면색을 계산해,
씬의 잉크 색과 WCAG 대비를 구합니다(카드의 실제 픽셀을 샘플링하지는 않습니다).
`AAA / AA / AA large / below AA`로 등급을 매기고, 부족할 때 무엇을 올려야 하는지 한 줄로 알려 줍니다.

## 단축키

- `T` 툴 테마(라이트/다크) · `G` 그리드 · `R` 카드 배치 초기화

## 반응형

- **≥1180px** 3열(컨트롤 300 / 스테이지 / 내보내기·프리셋 350), 각 레일은 내부 스크롤 없이 1028px 높이에 맞춤
- **900–1179px** 스테이지 상단 전체 폭 + 아래 2열 레일, 페이지 세로 스크롤
- **≤899px** 1열, **≤639px** 세로 스택 캔버스 · 카드 1열 · 글자 크기 유지

## 구현 메모

- **스페큘러 보더**: `padding` + `mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0)` +
  `mask-composite: exclude`로 테두리 링만 남기고, 그 안에 `linear-gradient(angle, white α → 2% → white α)`를 채웁니다.
  `-webkit-mask-composite: xor`를 함께 넣어 Safari에서도 동일하게 보입니다.
- **그레인**: 140×140 feTurbulence(data URI) 타일을 `::after`에 `mix-blend-mode: overlay`로 얹습니다.
  불투명도는 `Surface noise / 100 × 0.5`로 매핑해 최대에서도 은은하게 유지됩니다.
- **디자인 좌표계**: 카드와 배경 요소(타이포·도형)는 모두 `.layer`(760×640) 안에 있어 같은 `transform: scale()`을 공유합니다.
  드래그 델타는 `scale`로 나눠 좌표를 맞추고, 카드 크기를 뺀 범위로 클램프합니다.
- **내보내기 일치**: 화면은 `--g-*` CSS 변수, 내보내기는 같은 문자열을 그대로 씁니다.
- 폰트는 Inter · JetBrains Mono 가변 폰트를 base64로 내장해 외부 요청이 0입니다.
