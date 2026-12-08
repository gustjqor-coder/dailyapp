# Bento Grid Studio

모던 **벤토 그리드(Bento Grid)** 레이아웃을 카드 블록으로 조립하고, 그리드 토큰과 카드 서피스를 실시간으로 다듬은 뒤 **CSS · Tailwind · Layout JSON**으로 바로 내보내는 단일 파일 레이아웃 컴포저입니다. 2026-12-09(Day 07) Daily App.

![Bento Grid Studio](preview.png)

## 이 앱으로 하는 일

- **벤토 캔버스** — 카드를 클릭해 선택하고 `col-span 1–4` · `row-span 1–3` · 앞/뒤 순서 이동 · 복제 · 삭제. 캔버스를 클릭하면 선택이 풀립니다.
- **카드 아키타입 6종** — KPI Metric(큰 숫자 + 증감 배지 + 스파크라인) · Feature Hero(아이콘 + 헤드라인 + CTA) · Mini Bar Chart · Media/Gradient Tile · Status/Checklist(진행 바) · Quote/Note(세리프 인용). 타입을 바꿔도 입력한 문구는 유지됩니다.
- **서피스 4종** — Default Surface · Inverted Dark · Accent Tint · Soft Outline. 카드마다 독립적으로 적용됩니다.
- **그리드 & 토큰** — 컬럼 3–6, Gap 8–32px, Row Height 110–180px, Corner Radius 8–32px, Card Padding 16–36px를 슬라이더로 실시간 조절. 캔버스 4종(Ivory · Paper · Graphite · Night)과 스튜디오 테마(Dark/Light)가 분리되어 있습니다.
- **반응형 미리보기** — Desktop(설정 컬럼) · Tablet(2컬럼 리플로우, row-span 2로 제한) · Mobile(1컬럼 스택, 행 높이 자동). 스테이지가 좁으면 캔버스가 자동으로 축소되어(fit) 잘리지 않습니다.
- **프리셋 5종 + 내 프리셋** — Linear Feature Bento · Apple Keynote Grid · SaaS Metrics Board · Designer Portfolio · Editorial 3-Card. 현재 상태를 이름 붙여 저장하고 불러오거나 삭제할 수 있으며 모두 `localStorage`에 남습니다.
- **원클릭 내보내기 3종** — Pure CSS Grid + HTML(반응형 미디어 쿼리 포함), Tailwind CSS(`grid-cols-*` · `col-span-*` · `row-span-*` arbitrary value), Layout JSON(토큰 + 카드). 코드 드로어에서 복사하거나 `.html` / `.json` 파일로 다운로드합니다.
- **상태 복원** — 카드 · 토큰 · 캔버스 · 테마 · 뷰포트가 새로고침 후에도 그대로입니다.

## 빠르게 열기

빌드도, 서버도, 외부 요청도 필요 없습니다. 폰트(Inter · JetBrains Mono)는 base64로 인라인되어 있습니다.

```bash
cd dailyapp/apps/2026-12-09-bento-grid-studio
open index.html            # macOS
# 또는
python3 -m http.server 8000 && open http://localhost:8000
```

## 화면 구성

| 영역 | 내용 |
| --- | --- |
| 01 Grid & rhythm | 컬럼 수, Gap, Row height, Corner radius, Card padding |
| 02 Canvas | Ivory · Paper · Graphite · Night 캔버스 팔레트 |
| 03 Studio | 스튜디오 Dark/Light 테마, 단축키 안내 |
| 중앙 스테이지 | Desktop/Tablet/Mobile 프리뷰, 자동 fit 축소, 카드 선택 |
| 하단 인스펙터 | 선택 카드의 타입 · 서피스 · 스팬 · 순서 · 복제/삭제 · 문구 4필드 |
| 04 Presets | 내장 5종, 내 프리셋 저장/불러오기/삭제 |
| 05 Export | CSS + HTML · Tailwind CSS · Layout JSON 드로어 |

## 미리보기 모드

| 모드 | 동작 |
| --- | --- |
| Desktop | 설정한 컬럼 수 그대로. 스테이지가 720px보다 좁으면 비율을 유지한 채 축소(fit) |
| Tablet | 2컬럼으로 리플로우, 2칸을 넘는 카드는 2칸으로, row-span은 최대 2 |
| Mobile | 1컬럼 스택, 행 높이 auto + 최소 높이, 문구가 잘리지 않도록 밀도 조정 |

## 단축키

| 키 | 동작 |
| --- | --- |
| `1` `2` `3` | Desktop / Tablet / Mobile 프리뷰 |
| `T` | 스튜디오 테마 전환 |
| `E` | 코드 드로어 열기 |
| `[` `]` | 선택 카드의 컬럼 스팬 −/+ |
| `←` `→` | 선택 카드 순서 이동 |
| `Delete` / `Backspace` | 선택 카드 삭제 |
| `Esc` | 선택 해제 / 드로어 닫기 |

## 참고

- 외부 요청이 전혀 없습니다(CDN · 웹폰트 · 이미지 없음). 카드 그래픽은 모두 CSS 그라디언트와 인라인 SVG입니다.
- `color-mix()`와 컨테이너 쿼리를 사용하므로 Chrome 111+ / Safari 16.4+ 이상에서 가장 정확합니다. 내보내는 CSS에도 `color-mix()`가 포함됩니다.
- 내보낸 코드는 데스크톱 컬럼 수를 기준으로 하며, `max-width: 900px` 이하에서 2컬럼, `560px` 이하에서 1컬럼으로 떨어지는 미디어 쿼리가 함께 나옵니다.
- 커스텀 프리셋은 브라우저 `localStorage`에만 저장됩니다(계정 동기화 없음).
