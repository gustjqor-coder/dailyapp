# Metric & Sparkline Studio — KPI chart craft

대시보드·랜딩·앱 안의 **KPI 카드 스파크라인을 직접 만들고 그대로 내보내는 스튜디오**.
숫자 몇 개를 넣거나 시드로 시리즈를 만들고, 차트 6종 · 스타일 토큰 · 팔레트를 조절한 뒤, 실제 카드와 3열 대시보드에서 확인하고 독립 SVG · PNG · React JSX로 가져갑니다.

`index.html` 하나로 동작합니다 — 외부 CDN·폰트·이미지 요청 0, `file://`에서 바로 열립니다.

## 실행

```bash
cd dailyapp/apps/2026-12-12-metric-sparkline-studio
open index.html            # 또는 python3 -m http.server 8000
```

## 차트 6종

| # | 차트 | 특징 |
| --- | --- | --- |
| 01 | Smooth Area | 카테시안 곡선(Catmull-Rom) 영역 + 3단 그라데이션, 끝점 도트와 펄스 |
| 02 | Line & Markers | 직선 · 스무스 · 스텝 3모드를 즉시 전환, 40개 이하일 때 포인트 마커 |
| 03 | Rounded Bars | 막대 너비·라운드 조절, 최대 막대 강조 · 최소 막대 감쇠 |
| 04 | Win / Loss Delta | 0 기준선 위아래로 색을 나눈 증감 막대 (음수는 보색 계열) |
| 05 | Radial Ring | 끝값 ÷ 최대값 진행률 도넛, 가운데에 값과 % 표시 |
| 06 | Activity Heatmap | 7행 × 4주 = 28칸, 값 크기로 5단 명도, 마지막 셀에 테두리 강조 |

## 데이터

- **Series** — 쉼표/공백 구분 숫자 붙여넣기 (`Apply values` 또는 `⌘/Ctrl + Enter`)
- **Generate** — 시드 + 트렌드(Rising · Falling · Volatile · Seasonal)로 8–40 포인트 생성. 같은 시드는 항상 같은 시리즈(mulberry32)
- **Inline edit** — 포인트별 숫자 칸에서 직접 수정, `+ Point` / `− Point` / `⇄` 역순
- **호버** — 포인트(막대·히트맵 셀)마다 세로 가이드와 툴팁: 값, 전 포인트 대비 Δ%, 포인트 번호

## KPI 카드 프리뷰

- **Single card** — 라벨(대문자 트래킹) · 현재값 · 증감 배지 · 스파크라인. 카드 하단에 Min / Average / Max / Last change 요약
- **Dashboard** — 같은 시리즈에서 뽑은 지표 3개를 3열 카드로: 현재값, 5-pt 이동평균(라인), 기간 Δ(델타 막대). 팔레트 색을 44°·−46° 회전해 구분

## 스타일 · 프리셋 · 내보내기

- **Shape** — Stroke 1–6, Tension 0–1(스무스 전용), Corner radius, Padding, Bar width / round, Area fill · Markers · Extremes · Guides 토글
- **Palette** — Iris · Mint · Cobalt · Ember · Graphite + 커스텀 HEX(컬러 피커/HEX 입력 동기화)
- **Presets** — Stripe Revenue · Linear Velocity · Vercel Latency · Habit Streak · Portfolio Delta
- **My presets** — 이름 붙여 저장, 클릭해 불러오기, ✕로 삭제 (localStorage 최대 24개, 새로고침 후에도 유지)
- **Export**
  - `Copy SVG` — `<svg xmlns=… width/height/viewBox>` 독립 마크업
  - `.svg file` / `PNG 1×` / `PNG 2×` — 오프스크린 Canvas 래스터화 (2×는 카드 픽셀 그대로 2배)
  - `Copy React JSX` — 현재 데이터가 박힌 의존성 없는 `<Sparkline />` 컴포넌트

## 단축키

`1`–`6` 차트 타입 · `G` 시리즈 생성 · `V` 뷰 전환 · `D` 테마 · `C` SVG 복사 · `S` 프리셋 저장

## 검증

Playwright Chromium, `file://` 기준.

- 1600×1028 / 1024×900 / 390×844 — 가로 오버플로 0, 카드가 뷰포트 안에 들어옴
- 콘솔·페이지 에러 0, 외부 네트워크 요청 0 (Inter · JetBrains Mono는 base64 임베드)
- 66개 자동 체크: 차트 6종 전환 · 호버 툴팁 · 데이터 입력/생성(시드 결정성)/인라인 편집/추가·삭제 · 대시보드 3카드 · 팔레트·커스텀 HEX · 프리셋 적용 · 저장/새로고침 복원/삭제 · SVG 복사 · SVG·PNG 2× 다운로드 · JSX 복사 · 테마 · 단축키
