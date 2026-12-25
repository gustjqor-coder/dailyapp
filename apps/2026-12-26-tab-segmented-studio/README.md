# Tab & Segmented Control Studio — Day 24 (2026-12-26)

웹·앱 **탭 바(Tab bar)와 세그멘티드 컨트롤(Segmented control)** 의 슬라이딩 인디케이터를 직접 만져 보고,
6종 룩 · 4종 인디케이터 · 3종 모션으로 다듬어 **CSS / Tailwind / React TSX** 로 내보내는 단일 파일 스튜디오입니다.

- 실행 파일: `index.html` (외부 빌드·네트워크 요청 0, 더블클릭으로 바로 열림)
- 대표 스크린샷: `preview.png` (3200×2056, DPR 2, Billing View · iOS Segmented · Sliding Pill · Spring Slide · Annual 활성)
- 워크스페이스 사본: `/workspace/downloads/daily-app-2026-12-26.png`

## 핵심 기능

### 1. 시나리오 6종
| 시나리오 | 탭 | 패널 하이라이트 |
| --- | --- | --- |
| **Billing View** | Monthly · Annual `−20%` · Enterprise `SSO` | 월/연간/엔터프라이즈 요금 KPI·체크리스트 |
| **Settings Nav** | General · Security · Team · Billing · API (아이콘 5종) | 설정 행 목록 (값·상태 칩) |
| **Analytics Range** | 24H · 7D · 30D · 90D · YTD | Visitors 증감 + 12주 바 차트 + 세션 지표 |
| **Editor Mode** | Design · Code · Preview (아이콘) | 아트보드 목업 / 하이라이트 코드 스니펫 / 브라우저 목업 |
| **Inbox Filter** | All `24` · Unread `7` · Mentioned `3` · Archived `148` | 메일 목록 (읽지 않음 점·굵기) |
| **Korean Local** | 전체 `12` · 진행 중 `4` · 완료 `7` · 보관 `1` | 한국어 업무 보드 (KPI + 상태 칩) |

### 2. 룩 6종
`iOS Segmented` · `Stripe Underline` · `Linear Midnight` · `Vercel Crisp` · `Soft Pill` · `Neo-Brutal`

각 룩은 캔버스·서피스·크롬·인디케이터·배지·활성 글자색 토큰을 모두 포함하며, 룩을 고르면 대표 인디케이터
(iOS/Linear/Soft/Neo-Brutal → Sliding Pill, Stripe/Vercel → Bottom Underline)와 강조색이 함께 잡힙니다. 이후 인디케이터는 자유롭게 바꿀 수 있습니다.

### 3. 인디케이터 4종 · 모션 3종
- **인디케이터**: `Sliding Pill`(뒤에서 채우는 알약) · `Bottom Underline`(하단 바) · `Top Border`(상단 바) · `Floating Outline`(탭보다 살짝 큰 2px 링 + 글로우)
- **모션**: `Spring Slide` `420ms cubic-bezier(.34,1.56,.64,1)` · `Smooth Ease` `260ms cubic-bezier(.22,.61,.36,1)` · `Instant Snap` `0ms linear`
- **`prefers-reduced-motion` 시뮬레이션** 토글: 스테이지에 `data-reduced="1"` 을 걸어 전환·패널 애니메이션을 즉시 끕니다. 내보내는 CSS에는 실제 `@media (prefers-reduced-motion: reduce)` 규칙이 포함됩니다.
- **Motion Curve 카드**: 현재 모션의 베지어 곡선을 SVG로 그리고, 탭을 바꿀 때 점이 같은 duration/easing으로 굴러갑니다.

### 4. 실제 탭 인터랙션 (ARIA 완비)
- 클릭 / `←` `→` / `Home` `End` 키로 탭 전환 · 포커스 이동, 비활성 탭은 건너뜀 (자동 활성화 패턴)
- `role="tablist"` · `role="tab"` · `aria-selected` · `aria-controls` · `tabindex` 로빙 · `role="tabpanel"` · `aria-labelledby`
- 인디케이터는 `getBoundingClientRect()` 실측 좌표(`--ts-ix`, `--ts-iw`) + `ResizeObserver` 로 위치·폭을 갱신해 부드럽게 슬라이딩
- 탭을 바꾸면 아래 패널 콘텐츠(`role="tabpanel"`)도 함께 전환되고 `ts-panel-in` 애니메이션이 재생됨
- 스테이지 하단 **Design Spec 스트립**에 현재 활성 탭 · 실측 x · 폭 · duration · easing을 실시간 표시

### 5. 컨트롤
- 시나리오 6 · 룩 6 · 인디케이터 4 · 모션 3
- 사이즈 `SM 32px` / `MD 38px` / `LG 46px`, corner radius 슬라이더 `0–999`(Sharp/6/10/14/Pill 빠른 칩)
- 강조색 스와치 9종 + HEX 입력 + 컬러 피커 (밝기에 따라 `ink` 자동 대비 — `#ff5941`은 어두운 글자, `#6366f1`은 흰 글자)
- 옵션 토글: **Full width ↔ Fit content**, **Tab icons**, **Count / value badges**, **Disable last tab** (`disabled` + `aria-disabled`, 키보드 탐색에서 제외)
- 라이트/다크 앱 테마 (`data-theme` 를 `<html>`에도 적용, `localStorage` 유지)

### 6. 내보내기 3종 · 프리셋
- **CSS** — `buildTabCSS(S, false)` 그대로. `:root` 토큰 + `.ts-tabs / .ts-tab / .ts-ind / .ts-badge / .ts-panel` 규칙 + `@media (prefers-reduced-motion: reduce)`
- **Tailwind** — `tailwind.config.js` extend 블록 + 유틸리티 클래스 `Tabs.tsx`(동일한 실측 슬라이딩 로직)
- **React TSX** — `TAB_CSS`(CSS 탭과 **바이트 단위 동일**) + `TABS` 데이터 + `SlidingTabs` · `TabPanel` · `DemoTabs` (ResizeObserver, 키보드 내비게이션, ARIA 포함)
- 복사 버튼(클립보드) · 파일 다운로드(`tabs.css` / `tabs.tailwind.tsx` / `Tabs.tsx`)
- **My Presets**: 이름을 붙여 저장 · 불러오기 · 삭제 (`localStorage`), 새로고침 후 상태·테마·프리셋 복원
- 단축키: `1–6` 시나리오 · `R` 인디케이터 슬라이드 리플레이 · `T` 테마 · `C` 코드 복사

## 실행 방법
```bash
# 그냥 열기
open index.html            # macOS
xdg-open index.html        # Linux
# 또는 로컬 서버
python3 -m http.server 8080   # → http://localhost:8080/
```
빌드 도구·설치 과정 없이 단일 `index.html`(Inter · JetBrains Mono 서브셋 woff2 base64 내장)만 있으면 동작합니다.

## 구조
```
index.html   # 단일 파일: 앱 셸 CSS + 스테이지 크롬 CSS + 데이터 + 토큰 + buildTabCSS() + export + 앱 로직
README.md    # 이 문서
CLAUDE.md    # Claude Code용 구조·확장 메모
preview.png  # 3200×2056 대표 스크린샷 (DPR 2)
```

## 검증 결과 (Playwright Chromium, `file://` 로드)
- **159 / 159 자동 체크 통과** (`verify.py`, 2026-12-26)
  - 로드·레이아웃: 콘솔·페이지 에러 0, 외부 요청 0, Inter·JetBrains Mono 로드, 1600×1028에서 좌·우 레일 내부 스크롤 0 · 스테이지 내부 스크롤 0 · 가로 오버플로 0
  - 단일 출처 CSS: 라이브 CSS(`#tsStage` 스코프) === `buildTabCSS(S,true)`, 스코프를 제거하면 CSS 탭(`buildTabCSS(S,false)`)과 문자열 일치, React `TAB_CSS` === CSS 탭(바이트 단위), 변수 참조·괄호 균형·템플릿 안전성
  - 인터랙션: 클릭·`←/→/Home/End` 전환, 인디케이터 실측 x·width 일치(< 0.6px), roving tabindex, `aria-selected`/`aria-labelledby`, 패널 전환, 리플레이(`R`), `Next tab` 랩어라운드
  - 비활성 탭: 토글 시 활성 재지정, 클릭 무시, `End`/`←→` 건너뛰기, opacity 0.42
  - 옵션 4종: Fit content(중앙 정렬) ↔ Full width, 아이콘·배지 on/off가 DOM·내보내기 데이터에 반영
  - 인디케이터 4종 × 모션 3종 × reduced-motion 시뮬레이션: 규칙·실측 기하·transition/animation 값 확인, 모션별 곡선 3종이 서로 다름
  - 시나리오 6종 × 전체 탭(24개 상태) 패널 렌더·ARIA·인디케이터 정렬, 룩 6종 토큰·배경·보더 확인
  - 사이즈 SM/MD/LG, radius 0/14/999, 스와치·HEX·컬러피커·대비 ink
  - 내보내기 3탭 내용 일치, 클립보드 복사(실값 확인), 다운로드 3종 파일명·내용 일치
  - 프리셋 저장/Enter 저장/적용/삭제, 새로고침 후 상태·테마·프리셋 복원, 테마·단축키
  - 반응형: 1024×900(스테이지 상단 + 레일 2열), 390×844(1열·탭 바 가로 스크롤·문서 오버플로 0), 20개 폭 × 4개 시나리오 폭 스윕에서 가로 오버플로 0
- 대표 스크린샷: 3200×2056 PNG (DPR 2), `preview.png` / `downloads/daily-app-2026-12-26.png`
- 파일 크기: `index.html` 약 247 KB (253,054 bytes, 글꼴 base64 포함), `preview.png` 약 629 KB (643,688 bytes)

## 참고
- 앱 화면(좌우 레일)의 라이트/다크 테마와 스테이지의 룩(캔버스)은 독립입니다. Linear Midnight는 스테이지가 어두운 룩입니다.
- 390px 이하에서는 탭 바가 `.tabwrap` 안에서 가로 스크롤됩니다(문서 자체는 가로 스크롤 없음).
- 내보내는 CSS의 폰트 스택은 `Inter` / `JetBrains Mono`를 우선 참조하므로, 다른 프로젝트에서는 해당 폰트를 연결하거나 시스템 폴백을 그대로 사용하면 됩니다.
