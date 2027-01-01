# Data Table & Filter Grid Studio — Day 31 (2027-01-02)

정렬·검색·상태 필터·체크박스 다중 선택(벌크 액션 바)·컬럼 토글·행 밀도·페이지네이션·스티키 헤더를 갖춘
인터랙티브 **데이터 테이블 UI 컴포저**를 **시나리오 6종 · 레이아웃 4종 · 룩 6종 · 밀도 3종**으로 조율하고
**CSS / Tailwind / React TSX** 로 내보내는 단일 파일 스튜디오입니다.

- 실행 파일: `index.html` (외부 빌드·네트워크 요청 0, 더블클릭으로 바로 열림)
- 대표 스크린샷: `preview.png` (3200×2056, DPR 2 — Korean Local · Clean Rows · Stripe Clean · Default 42px · r10 · “완료” 필터 · 3건 선택 → 벌크 액션 바)
- 워크스페이스 사본: `/workspace/downloads/daily-app-2027-01-02.png`

## 핵심 기능

### 1. 시나리오 6종 (배경 페이지 · 컬럼 · 상태 필터 · 데이터까지 시나리오별로 바뀜)
| 시나리오 | 컬럼 | 상태 필터 | 데이터 |
| --- | --- | --- | --- |
| **SaaS Invoices** | Invoice · Customer(아바타) · Amount · Status · Date | All 14 / Paid 7 / Open 4 / Overdue 3 | 인보이스 14건 (INV-2028 ~ INV-2041) |
| **Team Members** | Member(아바타 이니셜) · Role · Access · Last active · Status | All / Active 9 / Invited 3 / Suspended 2 | 팀원 14명 (Owner·Admin·Editor·Viewer) |
| **Order Fulfillment** | Order · Product · Qty · Shipping · Total | All / Delivered 6 / In Transit 3 / Packing 3 / Delayed 2 | 주문 14건 |
| **API Request Logs** | Method(메서드 배지) · Endpoint · Code · Latency · Time | All / 2xx 9 / 4xx 3 / 5xx 2 | 요청 로그 14건 |
| **Feature Flags** | Flag key · Env · Rollout(%) · Owner · Status | All / Enabled 5 / Partial 6 / Disabled 3 | 플래그 14개 |
| **Korean Local** | 내역 · 구분 · 금액(₩) · 상태 · 날짜 | 전체 14 / 완료 8 / 예정 4 / 확인필요 2 | 분당·야탑 생활비·포인트 14건 (매화어린이집 필요경비, 네이버페이 적립, 탄천 스케이트장, 성남사랑상품권 등) |

시나리오를 고르면 배경 앱 바·제목·부제·검색 플레이스홀더·컬럼·필터 칩·정렬 기본값·CSV 파일명·한국어 UI(벌크 바·푸터·피드)가 모두 바뀝니다.

### 2. 레이아웃 4종
- **Clean Rows** — 행 아래 헤어라인만 있는 기본형. 표 컨테이너는 둥근 카드 + 그림자.
- **Zebra Striped** — 짝수 행에 `--dt-surface2` 교대 채움. 선택/호버 상태는 그 위에 덮입니다.
- **Bordered Grid** — 셀마다 세로 그리드 라인 + 헤더 배경 `surface2`.
- **Elevated Cards** — `border-spacing: 0 var(--dt-card-gap)` 로 행 사이 간격을 두고, 각 행을 좌우 둥근 카드(상·하 보더 + 첫/끝 셀 라운드)로 만듭니다.

### 3. 룩 6종 (대표 강조색 · 모서리 반경 · 캔버스 · 서피스 · 그림자가 함께 잡힘)
`Stripe Clean`(#635bff · r10) · `Linear Midnight`(#5e6ad2 · r8 · 다크, 배지 안쪽 링·헤더 하단 라인) ·
`Vercel Crisp`(#111111 · r6 · 활성 칩 잉크 반전·각진 배지) · `Soft Tint`(#6366f1 · r14 · 반투명 서피스 + `backdrop-filter: blur(16px) saturate(1.4)` + 메시 캔버스) ·
`Neo-Brutal`(#ff5941 · r3 · 2px 잉크 보더 + 하드 섀도 + 배지 테두리) · `Editorial Paper`(#a63d24 · r4 · 세리프 이탤릭 헤더·배지·칩)

### 4. 밀도 3종
- **Compact** 32px 행 · 11px 글자 · 헤더 28px
- **Default** 42px 행 · 12.5px 글자 · 헤더 32px
- **Comfy** 52px 행 · 13.5px 글자 · 헤더 36px

행 높이는 각 `td` 의 `height: var(--dt-row-h)` 로 고정되어 밀도 클릭 즉시 실측 높이가 32 / 42 / 52px 로 바뀝니다.

### 5. 인터랙션 & 접근성
- **실시간 검색** — 입력할 때마다 모든 컬럼(라벨·배지·이름·날짜 표시형까지)을 토큰 단위(공백 분리, 모두 포함)로 AND 검색. `Esc` 로 검색어 지우기. 결과가 없으면 `No rows match…` / `검색·필터 조건에 맞는 내역이 없습니다.`
- **상태 필터 칩** — 시나리오별 칩 + 개수. `aria-pressed`, 활성 칩은 강조색 채움.
- **정렬** — 컬럼 헤더의 버튼(`.dt-sort`)으로 오름차순 ↔ 내림차순 토글. 활성 컬럼은 `aria-sort="ascending|descending"`, 나머지는 `"none"`, 화살표 회전. 숫자 컬럼은 수치 비교, 문자열은 `localeCompare(…, 'ko'|'en', {numeric:true})`, 동점은 id 순.
- **다중 선택 & 벌크 액션 바** — 행 체크박스(`aria-label="Select row …"`), 헤더 전체 선택(페이지 행 전체, 부분 선택 시 `indeterminate` 대시), 선택 시 상단에 **Bulk Action Bar**(`N selected` / `N건 선택` · Clear / 선택 해제 · Export CSV / CSV 내보내기) 표시. `data-sel="true"` 행은 `accent-soft` 배경.
- **컬럼 표시/숨김** — 좌측 Columns 칩(체크박스 모양 + `aria-pressed`). 최소 1개 컬럼은 항상 남기며, 마지막 컬럼을 숨기려 하면 피드에 오류 메시지.
- **페이지네이션** — 페이지 크기 5 / 8 / 10행, Prev/Next + 페이지 번호(`aria-current="page"`), `Showing 1–8 of 14` / `전체 14건 중 1–8`. 페이지네이션 OFF 시 전체 행을 렌더하고 페이저 숨김.
- **Options 토글 4종** — Sticky header(`position: sticky` 헤더, OFF 시 스크롤과 함께 사라짐) · Show checkboxes(끄면 체크박스 컬럼과 선택이 숨고 해제) · Show pagination · Show row hover.
- **ARIA** — `table` + `caption`(sr) · `th scope="col"` + `aria-sort` · 체크박스 `aria-label` · 필터 그룹 `role="group"` · 벌크 바 `role="region"` · 페이저 `nav` + `aria-label` · 검색 `aria-label` · 피드 바 `role="status" aria-live="polite"`. 모든 토글·칩·버튼은 `:focus-visible` 아웃라인.
- **CSV 내보내기** — 툴바 `Export CSV` 는 현재 필터/정렬된 전체 행(보이는 컬럼·표시 문자열), 벌크 바 `Export CSV` 는 선택 행만. UTF-8 BOM + CRLF, 쉼표·줄바꿈 값은 큰따옴표 이스케이프. 파일명 `invoices.csv` / `invoices-selected.csv` / `korean-local.csv` 등.

### 6. 컨트롤 · 실측 스펙 · 내보내기 · 프리셋
- **Shape & Accent** — Rows per page 5/8/10 · Corner radius 0–20 슬라이더 + 퀵칩(0·4·8·12·16·20) · Accent 스와치 9종 / HEX 입력 / 컬러피커(휘도 기반 contrast ink, 흰/검 자동).
- **Design Spec 실측 스트립** — Rows(총/표시) · Table W×H(`getBoundingClientRect` 실측, ResizeObserver 로 추적) · Columns(표시/전체) · Density · Sort · A11y.
- **Export 탭 3종** — `CSS`(=`buildTableCSS(S,false)`) · `Tailwind`(`tw` config extend + 유틸리티 기반 DataTable) · `React TSX`(`TABLE_CSS` 템플릿 리터럴 + 동작하는 `DataTable` 컴포넌트 + `DemoDataTable`). React 탭의 `TABLE_CSS` 는 CSS 탭과 **바이트 단위 일치**.
- **복사·다운로드** — 클립보드 복사(폴백 포함), `data-table.css` · `data-table.tailwind.tsx` · `DataTable.tsx` 다운로드.
- **My Presets** — localStorage 에 최대 12개 저장/적용/삭제. 시나리오·레이아웃·룩·밀도·반경·강조색·페이지 크기·토글·컬럼·검색·필터·정렬·페이지·선택까지 복원하며 새로고침 후에도 유지됩니다.

### 단축키
| 키 | 동작 |
| --- | --- |
| `1–6` | 시나리오 전환 |
| `R` | 보기 초기화 (검색·필터·정렬·컬럼·페이지·선택) |
| `T` | 라이트/다크 테마 (localStorage 유지) |
| `C` | 현재 코드 탭 복사 |
| 입력창 안 `Esc` | 검색어 지우기 |

## 실행 방법
```bash
# 그냥 열기
open index.html          # macOS  ·  탐색기에서 더블클릭 (Windows)
# 또는 로컬 서버
python3 -m http.server 8080   # → http://localhost:8080
```

## 구조
```
index.html   # 앱 전체 (앱 셸 CSS + 스테이지 크롬 CSS + HTML 골격 + 데이터/토큰/buildTableCSS/export/상태/렌더/이벤트)
README.md    # 이 문서
CLAUDE.md    # Claude Code용 구조·확장 메모
preview.png  # 3200×2056 대표 스크린샷 (DPR 2)
```

## 검증 결과 (Playwright Chromium, `file://` 로드, 2027-01-02)
- **909 / 909 자동 체크 통과** (`/workspace/.tmp/day31/verify.py`)
  - **A. 로드 (18)** — 콘솔·페이지 에러 0, 외부 요청 0(`file://` 포함), Inter·JetBrains Mono `@font-face` 주입, 타일 6/4/6/3·토글 4·컬럼 칩 5, 기본 상태(invoices · clean · Stripe Clean · default · 8/page)와 기본 토글 4종 ON.
  - **B. 단일 출처 CSS (11)** — 라이브 `<style id="liveDtCss">` === `buildTableCSS(S,true)`, CSS 탭 === `buildTableCSS(S,false)`, React `TABLE_CSS` === CSS 탭(바이트 일치), Tailwind/React 탭 전환·컴포넌트 계약.
  - **C. 시나리오 6종 (약 560)** — 제목·행 수·컬럼 수·필터 칩 수, `scope="col"`·`aria-sort`(기본 정렬 컬럼 1개만 ascending/descending) · 체크박스 `aria-label` · 캡션, 필터 칩 클릭별 상태/개수/`aria-pressed`, 검색 좁힘·초기화, 숫자/문자 정렬 순서·`aria-sort` 갱신·방향 플립, 행 선택 → 벌크 바·`indeterminate`·`data-sel`, 전체 선택(8) → clear, 컬럼 숨김/표시(th 제거), 페이지 2(6행)·Prev/Next·`aria-current`·비활성 경계, 페이지 크기 5(3페이지)/10(2페이지), 밀도 32/42/52px 실측, 레이아웃 4종 `data-layout` + zebra 채움 차이·bordered 셀 보더·cards `border-spacing`·clean 보더 없음, 룩 6종 강조색·반경·캔버스 토큰·live CSS 반영, 실측 스펙 스트립, 빈 상태, Reset view.
  - **D. CSV 내보내기 (8)** — 툴바 다운로드 `invoices.csv`(헤더+14행·정렬 순서·금액/날짜 이스케이프), 벌크 다운로드 `invoices-selected.csv`(선택 2행만), Korean Local BOM·한글 헤더·`₩285,000`.
  - **E. 반응형 (30)** — 1600×1028 / 1024×900 / 390×844 문서·`.dt-page` 가로 오버플로 0, 1600 좌·우 레일 내부 스크롤 0, 390 에서 `.dt-scroll` 내부 가로 스크롤(590 > 344)과 스테이지 높이 ≥ 500, **16개 폭 × 4 시나리오 = 64회** 스윕 오버플로 0.
  - **F. 토글 4종 (16)** — Sticky header ON 시 헤더 고정 / OFF 시 스크롤과 함께 이탈, Pagination OFF 14행·페이저 숨김, Checkboxes OFF 시 체크박스·선택 제거, Row hover ON/OFF 실제 마우스 호버 배경 차이.
  - **G. 컬럼 규칙·강조색 (12)** — 마지막 컬럼 숨김 차단(bad 피드), Reset 복원, radius 16/퀵칩, 스와치·HEX·컬러피커, 휘도 ink(짙은 초록 → #fff, 밝은 노랑 → #111).
  - **H. 프리셋 (12)** — 저장·메타·적용(상태 완전 일치 + UI 반영)·새로고침 후 상태/프리셋 유지·재적용·삭제·삭제 유지.
  - **I. 내보내기 (12)** — 복사(스낵), `data-table.css` 14,751B === CSS 탭, `data-table.tailwind.tsx` 14,138B, `DataTable.tsx` 28,099B + `TABLE_CSS` === CSS 탭.
  - **J. 테마·단축키 (10)** — 다크 셸 토큰, `2`/`6` 시나리오, `R` 보기 초기화(입력창까지), `T` 테마, `C` 복사 스낵.
  - **K. 매트릭스 (4)** — **6 시나리오 × 4 레이아웃 × 6 룩 = 144 조합** 모두 8행·40셀·테이블 렌더·`.dt-page` 오버플로 0, 전 과정 콘솔·페이지 에러 0, 외부 요청 0.
  - **L. 최종 스크린샷 (8)** — Korean Local · 완료 필터 · 3건 선택 상태(벌크 바 `3건 선택` · `CSV 내보내기`, 헤더 `indeterminate`, 8행), 3200×2056 PNG.
- 단일 파일 크기: `index.html` **279,937 B** (약 273KB, Inter · JetBrains Mono 서브셋 base64 포함)

## 디자인 메모
- 라이트 기준 `#e9ecf2` 캔버스 + 점 그리드 스테이지, 3열 **300 / 가변 / 344** 레이아웃(1600×1028), ≤1180px 세로 흐름(스테이지 86vh + 레일 2열), ≤760px 1열
- 스테이지 안의 가짜 앱 페이지(`.dt-top/.dt-inner/.dt-head`)는 앱 셸 CSS 에 있고 `--dt-*` 토큰으로만 색을 칠해 룩 전환이 페이지 전체에 따라옵니다. 테이블 컴포넌트(`.dt-app` 이하 툴바·벌크 바·스크롤 카드·테이블·푸터)는 전부 `buildTableCSS()` 안에 있어 CSS 탭/React `TABLE_CSS` 만으로 그대로 재현됩니다.
- 스크롤 컨테이너 `.dt-scroll` 이 `flex: 1` 인 카드이므로 헤더는 그 안에서 sticky 로 동작하고, 390px 에서는 `min-width: var(--dt-min-w)`(보이는 컬럼 수 × 118px, 최소 560px) 때문에 **표만 내부 가로 스크롤**되고 문서는 넘치지 않습니다.
- 상태 배지·메서드·코드는 같은 톤 클래스(`dt-t-good|warn|bad|info|neutral`)를 공유해 시나리오·룩 어디서나 일관된 색을 씁니다.
- 선택 행은 `accent-soft`, 호버는 `--dt-hover` 토큰 — zebra·cards 레이아웃 위에서도 선택이 항상 이깁니다(`.dt-page[data-layout]` 특이도로 정렬).
