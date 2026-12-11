# CLAUDE.md — Metric & Sparkline Studio

이 폴더는 **단일 파일** 미니 웹앱입니다. 빌드 도구 없이 `index.html`만 열면 동작합니다.
Claude Code로 이어서 확장할 때 아래 구조와 규칙을 먼저 읽어 주세요.

## 파일 구성

```
2026-12-12-metric-sparkline-studio/
├── index.html   # 앱 전체 (HTML + <style> 1블록 + <script> 1블록, ~190KB)
├── README.md    # 기능 요약
├── CLAUDE.md    # 이 문서
└── preview.png  # 대표 스크린샷 (1600×1028, DPR 2 — Stripe Revenue 프리셋 + 호버 툴팁)
```

## 실행 / 확인

```bash
open index.html                                   # macOS
python3 -m http.server 8000                       # 로컬 서버 (선택)
```

외부 요청이 0이어야 합니다. 폰트는 `<style>` 첫머리의 `@font-face` base64(Inter, JetBrains Mono, latin subset) 하나뿐입니다.

## 구조

```
<script>
 ├─ utils            mulberry32(시드 PRNG), hex2rgb/rgb2hsl/hsl2hex, shiftHue, rgba, isHex
 ├─ TYPES / ICONS     차트 6종 메타 + 툴바 아이콘 경로
 ├─ PALETTES          Iris · Mint · Cobalt · Ember · Graphite
 ├─ gen(seed,trend,n) 시드 기반 시리즈 생성 (up/down/volatile/seasonal)
 ├─ PRESETS           큐레이션 5종 (state 부분집합을 그대로 덮어씀)
 ├─ state S           단일 진실 공급원. localStorage `mss.v1.state`에 저장/복원
 ├─ fmtNum             $ 접두 · %/ms/pts 접미 · 1e4 이상 k/M 축약
 ├─ scaleOf / pathFor / rectPath    스케일, Catmull-Rom(직선·스텝 분기), 라운드 사각 경로
 ├─ chartMarkup(type, values, color, w, h, {exp})   SVG 내부 마크업 + hit-test용 geo
 ├─ cards()           single이면 1장, dashboard면 3장(현재값·5-pt 평균·기간 Δ)
 ├─ renderStage()     카드 HTML 주입 → .chart 크기 측정 → SVG 주입 → hover 연결
 ├─ wireHover()       geo.kind = x | band | grid, 툴팁·가이드·도트 갱신
 ├─ syncControls / buildCells / commit    컨트롤 동기화, 인라인 표, 상태 저장
 ├─ currentExport() / downloadPng(scale) / jsxCode()   내보내기 4종
 ├─ renderPresets / applyPresetState      큐레이션·내 프리셋
 └─ wire()            이벤트, 단축키, ResizeObserver
</script>
```

## 핵심 모델

| 값 | 의미 |
| --- | --- |
| `S.values` | 포인트 배열(최대 64). 모든 차트의 유일한 데이터 소스 |
| `S.type` | area · line · bar · delta · ring · heat |
| `S.lineMode` | straight · smooth · step (tension은 smooth에서만 활성) |
| `S.padding` | SVG 안쪽 여백(px). 차트 높이의 1/3.4를 넘지 않게 클램프 |
| `S.radius` | 막대/히트맵 셀 모서리 계산에 쓰이는 공통 토큰 |
| `S.barWidth` / `S.barRound` | 밴드 대비 막대 너비, 라운드 비율(0–1) |
| `S.accent` / `S.palette` | HEX가 진실. 팔레트 버튼은 accent를 덮어쓰는 바로가기 |

## 지켜야 할 것

- **차트는 측정된 픽셀 크기로 그립니다.** `viewBox=0 0 w h` + `width/height` 동일, 1:1 렌더. `.chart`의 `clientWidth/clientHeight`가 0이면 기본값(320×120)으로 폴백.
- **내보내기는 같은 `chartMarkup()`을 `{exp:true}`로 호출**합니다. 별도 렌더러를 만들면 화면과 결과가 어긋납니다. `exp` 모드에서는 CSS 클래스(펄스 애니메이션, `var(--card)`) 대신 인라인 속성만 씁니다.
- **차트 안에 텍스트는 Ring의 중앙 수치뿐**입니다. 카드 라벨·값·배지는 HTML이 담당하므로 SVG 내보내기가 깔끔합니다. Ring 텍스트는 시스템 폰트 폴백을 포함한 폰트 스택을 씁니다(PNG 변환 시 Inter 미설치 환경 대비).
- **호버는 geo 객체로만** 동작합니다. 차트 타입을 추가하면 `chartMarkup`이 `{kind, px, py}` 또는 `{kind:'grid', cells}`를 반환해야 툴팁이 붙습니다.
- 상태를 바꾸는 모든 경로는 `set()/commit()`을 거칩니다. 직접 `S`를 고치면 `saveState()`를 반드시 호출하세요.
- 390px에서 `.types` 탭바는 가로 스크롤입니다(문서 오버플로 아님). 새 탭을 추가해도 문서 폭은 늘리지 마세요.

## 확장 아이디어

- **추가 차트**: 캔들/OHLC, 누적 스택 바, 듀얼 스파크라인(두 시리즈 비교), 목표선(threshold line)
- **내보내기**: `chartMarkup()`을 그대로 재사용해 Vue/Svelte 스니펫, Tailwind 클래스 조합, Figma용 SVG 아웃라인
- **데이터**: CSV 붙여넣기(라벨+값), 날짜 축, URL 해시에 상태 인코딩해 공유 링크 만들기
- **카드**: 라벨 옆 아이콘 슬롯, 하단 캡션, 두 번째 지표(보조 스파크라인) 추가
