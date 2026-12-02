# CLAUDE.md — Swatch & Contrast Lab

Claude Code로 이 앱을 이어서 확장할 때 읽는 문서입니다.

## 한 줄 요약

팔레트 4색(Background / Surface / Accent / Text)을 편집하면, WCAG 2.1 명도대비를 실시간 계산하고 실제 제품 UI 목업에 즉시 반영해 주는 **단일 파일 정적 웹앱**입니다.

## 실행

```bash
python3 -m http.server 8000   # 이 폴더에서
# http://localhost:8000/index.html
```

`index.html`을 더블클릭해도 동작하지만, `file://`에서는 클립보드 API가 막히는 브라우저가 있어 로컬 서버 실행을 권장합니다(복사 실패 시 `document.execCommand` 폴백이 있습니다).

## 구조 (index.html 한 파일)

| 구역 | 위치 | 설명 |
| --- | --- | --- |
| `<style>` | 상단 | `:root` 스튜디오 크롬 토큰 → top bar → panel(프리셋/토큰/대비) → stage(프리뷰) → 토스트 → 반응형 |
| `.topbar` | body | 브랜드 마크(현재 팔레트 4색), WCAG 상태 배지, Copy CSS / Copy tokens 버튼 |
| `aside.panel` | body | 프리셋 그리드(`#presets`), 토큰 편집기(`#tokens`), 대비 체크(`#checks`) — 모두 JS가 생성 |
| `section.stage` | body | Desktop/Mobile 세그먼트, `#preview` 목업, 하단 스펙 바(`#spec`) |
| `<script>` | 하단 | 상태·계산·렌더·내보내기·클립보드 |

### 스크립트 지도

```
PRESETS          큐레이션 팔레트 6종 (name, tag, bg, surface, accent, text)
TOKENS           편집 대상 4개 (key, label, usage, cssVar)
state            현재 팔레트 { bg, surface, accent, text }
normHex/hexToRgb WCAG 계산용 색 변환
blend(a,b,t)     sRGB 선형 보간 (파생 색 생성)
luminance/contrast  WCAG 2.1 상대 휘도와 대비율
accessibleMuted  AA(4.58:1)를 유지하는 가장 어두운 muted 색을 이진 탐색
derive(s)        muted·border·raised·accentSoft·accentInk 파생 값
checksData(d)    대비 체크 5종 정의 (텍스트 4 + UI 1)
renderChecks     배지 · 수치 · 상태 배지 렌더
applyPreview     --pv-* CSS 변수를 #preview에 주입 (전환은 CSS transition)
renderSpec       프리뷰 하단 팔레트 스펙 바
cssText/jsonText 내보내기 문자열 생성
copyText         Clipboard API → execCommand 폴백 → 토스트
update()         모든 렌더의 단일 진입점 (syncInputs → applyPreview → …)
readHash/writeHash  URL 해시로 팔레트 상태 보존
```

**중요:** 상태를 바꾼 뒤에는 항상 `update()`만 호출하세요. 입력 UI 동기화(`syncInputs`)는 `update()` 안에서 처리됩니다.

## 확장 아이디어

1. **APCA(Lc) 지원** — WCAG 2.2/3 초안의 지각 대비 알고리즘을 추가해 WCAG 2.1 비율과 나란히 표시.
2. **색각 이상 시뮬레이션** — protan/deutan/tritan 행렬을 프리뷰에 적용하는 토글.
3. **자동 수정 제안** — AA 미달 조합에서 "가장 가까운 통과 색"을 계산해 한 번에 적용(`accessibleMuted`의 역방향).
4. **이미지에서 팔레트 추출** — 드래그&드롭한 이미지를 canvas로 축소 후 k-means로 4색 추출.
5. **내보내기 확장** — Tailwind `theme.extend.colors`, SCSS 변수, Figma Tokens(JSON) 형식 추가.
6. **프리셋 저장/공유** — localStorage에 커스텀 프리셋 저장, URL 해시는 이미 지원하므로 공유 링크 UI만 붙이면 됨.
7. **프리뷰 컴포넌트 추가** — 탭, 테이블, 모달, 툴팁, 폼 에러 상태를 추가해 컴포넌트 커버리지 확대(단, 팔레트 변수만 사용할 것).
8. **다크/라이트 자동 반전** — 배경 토큰 하나로 반대 테마 팔레트를 생성하는 "Invert" 액션.

## 설계 결정과 주의사항

- **스튜디오 크롬은 중립색 고정**(`--paper`, `--ink`, `--line`). 편집 중인 팔레트가 유일한 색의 주인공이 되도록 하기 위한 의도입니다.
- **외부 요청 0건 유지** — Inter 폰트(latin subset)는 OFL 라이선스로 base64 임베드되어 있습니다. 폰트 교체 시 라이선스를 확인하세요.
- **접근성 기준값**은 `checksData()`의 `aa/aaa/ui` 임계값(4.5 / 7 / 3)에 모여 있습니다.
- **UI 문구는 영어**, 문서는 한국어입니다. 문구를 바꿀 때 `aria-label`도 함께 갱신하세요.
- 프리뷰 요소는 `background/color/border`에 `--pv-*` 변수만 쓰고, 전환 애니메이션은 `.pv-tint` 클래스가 담당합니다. 새 컴포넌트를 추가하면 `pv-tint`를 붙여야 팔레트 전환이 부드럽게 이어집니다.
- `prefers-reduced-motion`에서 모든 전환이 꺼지도록 처리되어 있습니다.
