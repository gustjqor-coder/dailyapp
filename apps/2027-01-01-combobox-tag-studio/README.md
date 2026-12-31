# Combobox & Tag Select Studio — Day 30 (2027-01-01)

검색형 콤보박스 · 멀티 태그 셀렉트 · 그룹형 드롭다운 UI를
**시나리오 6종 · 레이아웃 4종(Single Searchable · Multi Tag Chips · Grouped List · Inline Compact) · 룩 6종 · 모션 3종**으로 조율하고
**CSS / Tailwind / React TSX** 로 내보내는 단일 파일 스튜디오입니다.

- 실행 파일: `index.html` (외부 빌드·네트워크 요청 0, 더블클릭으로 바로 열림)
- 대표 스크린샷: `preview.png` (3200×2056, DPR 2 — Korean Local · Multi Tag Chips · Stripe Clean · Smooth Scale · MD · r10 · “분당” 검색 · 드롭다운 열림)
- 워크스페이스 사본: `/workspace/downloads/daily-app-2027-01-01.png`

## 핵심 기능

### 1. 시나리오 6종 (배경 페이지 · 라벨 · 옵션 · 기본 선택까지 시나리오별로 바뀜)
| 시나리오 | 옵션 | 기본 선택 · 레이아웃 | 특징 |
| --- | --- | --- | --- |
| **Assignee Select** | 6명 (이니셜 아바타 + 이메일·역할) | Maya Chen · Single Searchable | 단일 선택, 아바타 리드, 선택 시 입력값에 이름 표시 |
| **Tech Stack Tags** | 10개 (React · TypeScript · Next.js · Tailwind CSS …) | React, TypeScript, Tailwind CSS · Multi Tag Chips | 태그 칩 멀티 선택, 서브 문구까지 검색 |
| **Country / Timezone Search** | 11개 (국가 + 도시/시간대 + GMT) | South Korea · Single Searchable | `KR` `JP` 코드 배지, “Seoul”·“Berlin”·“GMT+5:30” 검색 |
| **Grouped Permissions** | 12개 · 4그룹 (Workspace · Content · Integrations · Security) | Manage members, Create projects · Grouped List | 스티키 그룹 헤더 + 잠긴 옵션 2개(`Owner only`, `Enterprise`) |
| **Creatable Labels** | 7개 (bug · design · docs …) | design, bug · Multi Tag Chips | 없는 라벨을 입력해 `Create “accessibility”` → Enter/클릭으로 생성 |
| **Korean Local** | 10개 (야탑역 · 분당 육아종합지원센터 · 탄천 산책로 · 성남사랑상품권 …) | 야탑역, 탄천 산책로 · Multi Tag Chips | 한글 검색·하이라이트, 한국어 UI 문구·푸터 |

시나리오를 고르면 어울리는 기본 레이아웃이 함께 잡히고(크리에이터블 시나리오는 Creatable 옵션도 자동 ON), 페이지 제목·앱 바·안내 문구·배지가 모두 시나리오별로 바뀝니다.

### 2. 레이아웃 4종
- **Single Searchable** — 한 줄 필드. 단일 선택은 아바타/코드 배지 + 선택 라벨이 입력값으로 보이고, 멀티 시나리오에서는 칩이 첫 1개만 보이고 나머지는 `+N` 으로 접힙니다.
- **Multi Tag Chips** — 필드 안에서 칩이 줄바꿈되며 입력창이 함께 흐릅니다(`display: contents` 칩 + flex-wrap 필드).
- **Grouped List** — 드롭다운에 스티키 섹션 헤더. 그룹이 있는 시나리오는 실제 4개 그룹, 평면 시나리오는 **Selected / All options** 자동 그룹으로 묶입니다. 헤더 왼쪽에 강조 레일.
- **Inline Compact** — 툴바 안에 들어가는 슬림 필드(260×32px) + 필드보다 넓은 320px 플로팅 메뉴(모바일에서는 100%).

### 3. 룩 6종 (룩마다 대표 강조색 · 모서리 반경 · 캔버스 · 서피스 · 그림자가 함께 잡힘)
`Stripe Clean`(#635bff · r10) · `Linear Midnight`(#5e6ad2 · r8 · 다크, 활성 행 왼쪽 강조 레일) ·
`Vercel Crisp`(#111111 · r6 · 활성 행이 잉크색으로 반전) · `Soft Tint`(#6366f1 · r14 · 반투명 서피스 + `backdrop-filter: blur(18px) saturate(1.5)` + 메시 캔버스) ·
`Neo-Brutal`(#ff5941 · r3 · 2px 보더 + `3px 3px 0 #111` 필드 / `5px 5px 0 #111` 메뉴 하드 섀도) · `Editorial Paper`(#a63d24 · r4 · 세리프 제목·그룹 헤더)

### 4. 검색 · 하이라이트 · 키보드 · 접근성
- **실시간 검색** — 입력할 때마다 라벨·서브 문구·국가 코드를 토큰 단위(공백 분리, 모두 포함)로 필터링하고 일치 부분을 `<mark>` 로 강조합니다. 결과가 없으면 `No matches for “…”` 안내.
- **키보드 내비게이션** — `↑`/`↓`(활성 옵션 이동, 비활성·잠긴 옵션 건너뜀) · `Home`/`End` · `Enter`(선택/생성, 활성 옵션이 없으면 유일한 결과 선택) · `Backspace`(검색어가 비었을 때 마지막 태그 삭제) · `Esc`(열림 닫기 → 다시 누르면 blur) · `Tab`(닫기). 닫힌 상태에서 `↓` 로 다시 열기, 입력창 밖 클릭으로 닫기.
- **ARIA** — 입력창 `role="combobox"` · `aria-expanded` · `aria-controls="cbListbox"` · `aria-autocomplete="list"` · `aria-activedescendant="cbOpt-…"` · `aria-label`; 목록 `role="listbox"`(+멀티에서 `aria-multiselectable="true"`); 그룹 `role="group" aria-label`; 옵션 `role="option"` · `aria-selected` · `aria-disabled`; 삭제/전체 지우기 버튼 `aria-label`; 피드 바 `role="status" aria-live="polite"`.
- **단일 선택 vs 멀티** — 단일(Assignee·Country)은 선택 시 닫히고 입력값에 라벨을 되돌립니다(다음 타이핑은 전체 선택 후 새 검색). 멀티는 선택 후에도 열려 있고 검색어만 비웁니다.
- **Clear all** — 툴바 버튼, 필드 안 × 버튼, 칩마다 × 버튼.

### 5. Options 토글 3종
- **Creatable (custom options)** — 어떤 시나리오에서든 검색어가 기존 라벨과 정확히 같지 않으면 목록 끝에 `＋ Create “…”` 행이 생깁니다(`role="option"`, 활성/키보드 대상). Enter·클릭으로 새 옵션을 만들어 `new-<slug>` id로 선택·칩·목록·export 데이터에 반영. (Creatable Labels 시나리오는 자동 ON)
- **Max tags limit (4)** — 멀티 선택이 4개에 도달하면 나머지 옵션이 `aria-disabled` + `Max 4` 노트가 붙고 키보드에서 건너뛰며, 클릭하면 “Max 4 tags reached” 피드가 뜹니다. 칩을 하나 지우면 즉시 풀립니다. 푸터에도 `Max 4 tags` 표시.
- **Disable last option** — 목록의 마지막 옵션을 `aria-disabled` + `Locked` 노트로 잠급니다(그룹 시나리오의 기본 잠금 옵션과 별개로 동작).

### 6. 모션 3종 + `prefers-reduced-motion` 시뮬레이션
- `Smooth Scale` 220ms `cubic-bezier(.22,.61,.36,1)` — `@keyframes cb-scale-in` (페이드 + 살짝 스케일)
- `Spring Drop` 300ms `cubic-bezier(.34,1.42,.64,1)` — `@keyframes cb-drop-in` (위에서 떨어지며 오버슈트)
- `Instant Snap` 0ms `linear` — 키프레임 없음
- **`prefers-reduced-motion` 시뮬레이션** — 스테이지 `data-reduced="1"` 로 전환·애니메이션을 끄고, 내보내는 CSS에는 실제 `@media (prefers-reduced-motion: reduce)` 규칙이 포함됩니다. **Motion Curve 카드**가 현재 베지어 곡선(스프링은 오버슈트 포함)을 그립니다.

### 7. 컨트롤 · 실측 스펙 · 내보내기 · 프리셋
- **Shape & Accent** — Size `SM 12.5 / MD 13.5 / LG 15`(필드 높이 34/42/50px · 옵션 행 30/36/42px · 칩 22/24/28px), Corner radius `0–24` 슬라이더 + 퀵칩(0 · 4 · 8 · 12 · 16 · 24), 강조색 스와치 9종 + HEX 입력 + 컬러 피커(휘도 기반 `ink` 자동 대비)
- **Design Spec 실측 스트립 (6칸)** — `State`(Open · N matches / Closed) · `Selected`(개수 + 첫 라벨) · `Control`(**`.cb-field` offsetWidth × offsetHeight px 실측**, ResizeObserver 갱신) · `Layout` · `Motion`(duration) · `A11y`(role · aria-expanded)
- **단일 출처 `buildComboboxCSS(S, live)`** — 하나의 함수가 ① 스테이지 라이브 CSS(`#cbStage` 스코프) ② CSS 탭(`:root` 토큰 + `.cb-*` 규칙) ③ React `COMBOBOX_CSS` 템플릿 리터럴을 만들고, CSS 탭과 `COMBOBOX_CSS` 는 **바이트 단위로 동일**합니다. 라이브 CSS는 스코프 접두사와 `data-reduced` 한 줄만 다릅니다.
- **내보내기 3탭** — CSS · Tailwind(`tailwind.config.js` extend + 유틸리티 클래스 `Combobox.tsx`) · React TSX(`COMBOBOX_CSS` + `CbOption`·`Highlight`·`OptionLead`·`Combobox`(필터·키보드·생성·max tags·ARIA) + `DemoCombobox`), 복사 버튼과 파일 다운로드(`combobox.css` / `combobox.tailwind.tsx` / `Combobox.tsx`)
- **My Presets** — 이름을 붙여 최대 12개 저장 · 적용 · 삭제(`localStorage`), 새로고침 후 상태(시나리오·레이아웃·룩·모션·사이즈·반경·강조색·선택·생성 태그·검색어·열림·옵션 3종)·테마·프리셋 복원
- **라이트/다크 스튜디오 테마**(`data-theme` 를 `<html>` 에도 적용, `localStorage` 유지)

### 단축키
| 키 | 동작 |
| --- | --- |
| `1`–`6` | 시나리오 전환 (기본 레이아웃 포함) |
| `R` | 드롭다운 열림 리플레이 (닫았다가 260ms 뒤 다시 열기) |
| `T` | 라이트/다크 테마 |
| `C` | 현재 코드 탭 복사 |
| (콤보박스 안) `↑` `↓` `Home` `End` `Enter` `Backspace` `Esc` | 검색·이동·선택·태그 삭제·닫기 |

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
index.html   # 단일 파일: 앱 셸 CSS + 스테이지 크롬 CSS + 데이터 + 토큰 + buildComboboxCSS() + export 3종 + 앱 로직
README.md    # 이 문서
CLAUDE.md    # Claude Code용 구조·확장 메모
preview.png  # 3200×2056 대표 스크린샷 (DPR 2)
```

## 검증 결과 (Playwright Chromium, `file://` 로드, 2027-01-01)
- **192 / 192 자동 체크 통과** (`/workspace/.tmp/day30/verify.py`)
  - **A. 로드·레이아웃 (10)** — 콘솔·페이지 에러 0, 외부 요청 0(`file://` 포함), Inter·JetBrains Mono 로드, 1600×1028 가로 오버플로 0·높이 고정, 좌·우 레일 내부 스크롤 0, 기본 상태(tags · multi · open · #635bff · r10 · Smooth Scale · MD · 3개 선택), 옵션 10·선택 3·칩 3
  - **B. 단일 출처 CSS (10)** — CSS 탭 === `buildComboboxCSS(S,false)`, 주입 라이브 CSS === `buildComboboxCSS(S,true)`(`#cbStage` 스코프), 라이브/export 차이는 스코프 접두사와 reduced 한 줄뿐, React `COMBOBOX_CSS` === CSS 탭(바이트 일치), Tailwind/React 구성요소, 강조색 변경 시 빌더·라이브·React 모두 갱신, DOM 칩 배경에 새 강조색 반영
  - **C. 시나리오 6종 (32)** — 상태·제목·기본 레이아웃·옵션/선택 개수·`role="combobox"`/`aria-expanded`/`aria-controls`/`aria-activedescendant`/`role="listbox"`/`role="option"`/`aria-selected`·`aria-multiselectable` 일치, 아바타 리드·선택 라벨, 국가 코드 배지, 그룹 4개(`role="group"`)·잠긴 옵션 2개, 크리에이터블 생성 행 조건, 한글 “분당” 검색·`<mark>`·한국어 문구
  - **D. 레이아웃 4종 (14)** — `data-layout`·CSS 규칙·오버플로 0, inline 필드 260×32·메뉴 320px, multi 칩 줄바꿈, 그룹 헤더 4종·평면 시나리오 Selected/All options 자동 그룹, single 칩 접힘(+N)
  - **E. 룩 6종 (10)** — 룩별 강조색·반경·캔버스 토큰, 다크 룩 캔버스 rgb(11,12,15), Neo-Brutal 하드 섀도 토큰·2px 보더, Vercel 활성 행 반전, 6종 CSS 서로 다름
  - **F. 모션 3종 (10)** — smooth/spring/snap 키프레임·duration·computed animation-name/timing, 스프링 커브 오버슈트, reduced 시뮬레이션(`animation:none`, `transition:0s`)과 media 규칙 export
  - **G. 인터랙션 (44)** — “re” 타이핑 필터(3건: React·Next.js·PostgreSQL), `<mark>`·스펙 State·`aria-activedescendant`, `End`/`Home`/`↑↓`, Enter 토글/재선택, Backspace 마지막 태그 삭제, Esc 닫기 후 ↓ 재열기, 칩 ×, 옵션 클릭, Clear all, 바깥 클릭, 필드 클릭 열기, 피드 바, 단일 선택(클릭·키보드·리드 아바타·선택 라벨), 그룹 잠금 행 건너뛰기·클릭 차단·피드, 크리에이터블(행 표시·Enter 생성·칩·목록·React export 반영·클릭 생성·기존 라벨이면 숨김), Max tags 4 제한·차단·해제, Disable last option
  - **H. 실측 스펙·사이즈 (9)** — Control 실측 === offsetWidth×offsetHeight, State/Selected/A11y 문구, SM<MD<LG 필드 높이, shapeMeta
  - **I. 반경·강조색 (13)** — radius 24·0·클램프·퀵칩·슬라이더, 스와치·HEX·컬러피커·휘도 ink(#ffe600→#111111)·잘못된 HEX 복원
  - **J. 내보내기 (12)** — 3탭 내용 일치, React 데이터 반영(시나리오·한국어·10옵션), 복사(스낵), `combobox.css`/`combobox.tailwind.tsx`/`Combobox.tsx` 다운로드(파일명·내용 일치), 룩 변경 시 CSS 반영
  - **K. 프리셋·저장 (7)** — 저장/목록/메타, 적용 시 시나리오·레이아웃·룩·모션·사이즈·반경·선택 복원, 새로고침 후 프리셋·상태 유지·렌더, 삭제
  - **L. 단축키·테마 (13)** — `T` 테마·저장·새로고침 유지·되돌리기, `1–6` 시나리오, 콤보박스 안 숫자 입력은 검색어로만, `R` 닫았다 재열기, `C` 복사
  - **M. 반응형 (9)** — **18개 폭 × 4 레이아웃 = 72회** + **18개 폭 × 6 시나리오 = 108회** 가로 오버플로 0, **6 시나리오 × 4 레이아웃 × 6 룩 × 3 모션 = 432 조합** 1600×1028 에서 필드·메뉴가 스테이지 안에 들어옴, 1024×900 스택 흐름, 390×844 1열(필드·메뉴 스테이지 내부, inline 포함)
  - **N. 최종 (2)** — 전 과정 콘솔·페이지 에러 0, 외부 요청 0
- 다운로드 산출물(기본 상태 기준): `combobox.css` 15.3KB · `combobox.tailwind.tsx` 11.6KB · `Combobox.tsx` 27.7KB
- 단일 파일 크기: `index.html` 약 278KB (Inter · JetBrains Mono 서브셋 base64 포함)

## 디자인 메모
- 라이트 기준 `#e9ecf2` 캔버스 + 점 그리드 스테이지, 3열 300 / 가변 / 344 레이아웃(1600×1028), ≤1180px 세로 흐름, ≤760px 1열
- 스테이지의 가짜 앱 페이지 6종은 모두 `--cb-*` 토큰으로만 색을 칠해 룩 전환이 페이지·필드·메뉴까지 함께 따라옵니다
- 칩 컨테이너는 `display: contents` 라서 칩과 입력창이 같은 flex 라인을 공유합니다 — multi/grouped 레이아웃은 필드에 `flex-wrap: wrap` 만 주면 칩이 자연스럽게 줄바꿈됩니다
- 옵션 반경은 `min(var(--cb-radius), 8px)`, 칩은 `min(var(--cb-radius), 999px)`, 버튼류는 `min(…, 10px)` 캡으로 radius 24 에서도 과하게 둥글어지지 않습니다
- 760px 이하에서는 목록 `max-height` 를 `min(var(--cb-list-h), 212px)` 로 줄여 390px 스테이지에서도 메뉴가 잘리지 않게 했습니다
