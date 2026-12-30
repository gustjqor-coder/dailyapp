# File Dropzone Studio — Day 29 (2026-12-31)

파일 업로드 · 드래그앤드롭 드롭존 · 업로드 큐 UI를
**레이아웃 4종(Dashed Card Dropzone · Compact Inline Bar · Split Queue · Minimal Text Link)**,
**시나리오 6종 · 룩 6종 · 모션 3종 · 상태 5종(Idle · Drag Over · Uploading · Complete · Error)** 으로 조율하고
**CSS / Tailwind / React TSX** 로 내보내는 단일 파일 스튜디오입니다.

- 실행 파일: `index.html` (외부 빌드·네트워크 요청 0, 더블클릭으로 바로 열림)
- 대표 스크린샷: `preview.png` (3200×2056, DPR 2 — Korean Local · Dashed Card Dropzone · Stripe Clean · Smooth Progress · MD · r12 · 혼합 큐 완료/업로드중 64%/오류)
- 워크스페이스 사본: `/workspace/downloads/daily-app-2026-12-31.png`

## 핵심 기능

### 1. 시나리오 6종 (배경 페이지 · 문구 · 허용 형식 · 샘플 파일까지 시나리오별로 바뀜)
| 시나리오 | 샘플 파일(큐) | 기본 레이아웃 | 뷰 | 배경 앱 |
| --- | --- | --- | --- | --- |
| **Document Upload** | `Master_Services_Agreement.pdf` 완료 · `SOW_Phase_2_Annex.docx` 64% · `Exhibit_B_Pricing.pdf` 24.6 MB 오류 | Dashed Card | list | Paperline |
| **Image Gallery** | 제주 사진 4장 + `broken_upload.heic` 확장자 오류 → **썸네일 그리드**(그라데이션 프리뷰) | Dashed Card | grid | Aperture |
| **Avatar / Single File** | `perry_profile_2026.jpg` 840 KB · 원형 아바타 프리뷰(P) | Dashed Card | list | Orbit |
| **CSV Data Import** | `transactions_2026-12.csv` 1,284행 검증 완료 · `.xlsx` 확장자 오류 · 7.8 MB 용량 오류 | Compact Bar | list | Ledgerly |
| **Multi-Asset Media Queue** | mp4 64% · svg 완료 · wav 완료 · mov 612 MB 오류 · mp3 38% (혼합 상태 5개) | Split Queue | list | Studio Bin |
| **Korean Local** | 연말정산·어린이집 서류 제출 — `2026_월세이체내역.pdf` 완료 · `2026_어린이집_재원증명서.pdf` 64% · `2026_소득금액증명_스캔.pdf` 10 MB 초과 오류 | Dashed Card | list | 우리 가족 서류함 |

시나리오를 고르면 어울리는 기본 레이아웃이 함께 잡히고, 시나리오별 `errSize` / `errExt` 문구로 Error 상태가 재현됩니다.

### 2. 레이아웃 4종
- **Dashed Card Dropzone** — 큰 점선 카드 + 업로드 아이콘 · 제목/허용 형식 힌트 · Browse 버튼, 아래에 큐 리스트
- **Compact Inline Bar** — 아이콘 + 문구 + Browse 버튼이 한 줄인 슬림 바(높이 64px)
- **Split Queue** — 좌측 드롭존 / 우측 테두리 있는 큐 패널의 2열 그리드(640px 이하에서 1열로 쌓임)
- **Minimal Text Link** — 박스·아이콘 없이 “Drop documents here, or <u>browse</u>” 텍스트 링크만

### 3. 룩 6종 (룩마다 대표 강조색·모서리 반경·서피스·점선 색·그림자·캔버스가 함께 잡힘)
`Stripe Clean`(#635bff · r12) · `Linear Midnight`(#5e6ad2 · r10 · 다크, 업로드 중 행 강조) ·
`Vercel Crisp`(#111111 · r8) · `Soft Tint`(#6366f1 · r16 · 반투명 서피스 + `backdrop-filter: blur(18px) saturate(1.5)` + 메시 캔버스) ·
`Neo-Brutal`(#ff5941 · r4 · 2px 점선 보더 + `4px 4px 0 #111` 하드 섀도 + Browse 버튼 하드 섀도) · `Editorial Paper`(#a63d24 · r6 · 세리프 제목)

### 4. 상태 5종 · 업로드 시뮬레이션 · 실제 로컬 파일
- **State 토글 (Idle · Drag · Upload · Done · Error)**
  - **Idle** — 시나리오의 혼합 큐(완료/업로드중/오류) 그대로, 점선 드롭존
  - **Drag Over** — 드롭존이 강조색 실선 + `accent-soft` 배경 + `scale` 팝, 안쪽에 “Drop to upload” 오버레이, 아이콘 반전
  - **Uploading** — 모든 파일이 64% / 38% / 22% … 진행 중, 진행 바 + % 표시
  - **Complete** — 모두 100% 완료 + 체크 아이콘, % 숨김
  - **Error** — 첫 파일 용량 초과 + 둘째 파일 확장자 불일치, 드롭존 보더 `bad` 색, 행마다 Retry 버튼
- **시뮬레이션 버튼** — `↑ Simulate Upload`(0%부터 차등 속도로 진행 → 완료), `⚠ Trigger Error`(용량/확장자 거부 2개), `✕ Clear Queue`(빈 큐 안내), 행마다 **Retry / × 삭제**
- **실제 로컬 파일** — 드롭존 클릭·`Enter`/`Space` 로 파일 선택, 드래그앤드롭(`dragover` → `data-drag="1"` 오버레이 → `drop`)으로 실제 파일이 큐에 추가됩니다. 크기·확장자는 옵션(최대 용량·확장자 필터)으로 검증하고, 이미지 파일은 `URL.createObjectURL` 로만 메모리 내 미리보기 — **어디로도 전송되지 않습니다**
- **모션 3종** — `Smooth Progress` 280ms `cubic-bezier(.22,.61,.36,1)`(진행 바 전환 + `dz-in` 페이드) · `Spring Pop` 380ms `cubic-bezier(.34,1.36,.64,1)`(`dz-pop` 스케일 팝) · `Instant Snap` 0ms
- **`prefers-reduced-motion` 시뮬레이션** — 스테이지 `data-reduced="1"` 로 전환·애니메이션을 끄고, 시뮬레이션은 즉시 완료로 스냅. 내보내는 CSS에는 실제 `@media (prefers-reduced-motion: reduce)` 규칙 포함. **Motion Curve 카드**에 현재 베지어 곡선 표시

### 5. 컨트롤 · 실측 스펙 · 내보내기 · 프리셋
- **Shape & Accent** — Size `SM 13 / MD 14 / LG 16`(제목 크기, 드롭존 패딩·아이콘·썸네일 함께), Corner radius `0–999` 슬라이더 + 퀵칩(Sharp · 4 · 8 · 12 · 20 · Pill), 강조색 스와치 9종 + HEX 입력 + 컬러 피커(휘도 기반 `ink` 자동 대비)
- **Options 토글** — `Multiple files` · `Max size limit` · `Extension filter` → 힌트 문구(`PDF, DOCX only · up to 20 MB · up to 5 files`)와 파일 입력의 `multiple`/`accept` 가 함께 바뀝니다
- **Design Spec 실측 스트립 (6칸)** — `State` · `Queue`(개수·상태 요약) · `Dropzone`(**실제 offsetWidth × offsetHeight px 실측**, ResizeObserver 로 갱신) · `Layout` · `Motion`(duration) · `A11y`
- **단일 출처 `buildDropzoneCSS(S, live)`** — 하나의 함수가 ① 스테이지 라이브 CSS(`#dzStage` 스코프) ② CSS 탭(`:root` 토큰 + `.dz-*` 규칙) ③ React `DROPZONE_CSS` 템플릿 리터럴을 만들고, CSS 탭과 `DROPZONE_CSS` 는 **바이트 단위로 동일**합니다.
- **내보내기 3탭** — CSS · Tailwind(`tailwind.config.js` extend + 유틸리티 클래스 `Dropzone.tsx`) · React TSX(`DROPZONE_CSS` + `Dropzone`(드래그/드롭·파일 선택·retry/remove·aria-live) + `DemoDropzone`), 복사 버튼과 파일 다운로드(`dropzone.css` / `dropzone.tailwind.tsx` / `Dropzone.tsx`)
- **My Presets** — 이름을 붙여 최대 12개 저장 · 적용 · 삭제(`localStorage`), 새로고침 후 상태(시나리오·레이아웃·상태·룩·모션·사이즈·반경·강조색·옵션 3종)·테마·프리셋 복원
- **라이트/다크 스튜디오 테마**(`data-theme` 를 `<html>` 에도 적용, `localStorage` 유지)

### 접근성
- 드롭존 `role="button"` · `tabindex="0"` · `aria-label="Upload files: PDF, DOCX · …"`, `Enter`/`Space` 로 파일 선택창 열기
- 큐 `role="list"` + `role="listitem"`, `aria-live="polite"`, 각 행 삭제/재시도 버튼에 `aria-label`
- 피드 바 `role="status" aria-live="polite"` — 상태 전환·업로드 완료·오류를 낭독

### 단축키
| 키 | 동작 |
| --- | --- |
| `1`–`6` | 시나리오 전환 (기본 레이아웃 포함) |
| `R` | 업로드 리플레이 (Simulate Upload) |
| `T` | 라이트/다크 테마 |
| `C` | 현재 코드 탭 복사 |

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
index.html   # 단일 파일: 앱 셸 CSS + 스테이지 크롬 CSS + 데이터 + 토큰 + buildDropzoneCSS() + export + 앱 로직
README.md    # 이 문서
CLAUDE.md    # Claude Code용 구조·확장 메모
preview.png  # 3200×2056 대표 스크린샷 (DPR 2)
```

## 검증 결과 (Playwright Chromium, `file://` 로드, 2026-12-31)
- **129 / 129 자동 체크 통과** (`verify.py`)
  - **A. 로드·레이아웃 (21)** — 콘솔·페이지 에러 0, 외부 요청 0, Inter·JetBrains Mono 로드, 1600×1028 문서 가로 오버플로 0, 좌·우 레일 내부 스크롤 0(974=974), 스테이지 페이지 스크롤 0, 기본 상태(document · dashed · idle · #635bff · r12 · Smooth Progress · MD), `role="button"`/`tabindex="0"`/`aria-label`, `aria-live="polite"`, 시드 큐(완료/64%/오류)와 64% 진행 바, 스펙 스트립 실측값
  - **B. 단일 출처 CSS (34)** — `DROPZONE_CSS` === CSS 탭(바이트 일치), 주입 라이브 CSS === `buildDropzoneCSS(S,true)`(`#dzStage` 스코프), export CSS는 `:root` + 비스코프, 룩 토큰·점선 보더·캔버스·Neo-Brutal 2px/하드 섀도, 사이즈 3종(제목 12.5/14/16px·드롭존 높이 증가), radius 0/999(드롭존 알약·아이템 12px 캡), 스와치/HEX/컬러피커/휘도 ink, 레이아웃 4종(행 배치·2열 그리드·테두리 제거·점선 복원), 모션 3종(`dz-in`/`dz-pop`/none + duration), reduced 시뮬레이션, 옵션 토글 → 힌트·`multiple`/`accept`
  - **C. 시나리오 6종 (15)** — 제목·큐 개수·뷰(list/grid), 갤러리 CSS 그리드 3열+·그라데이션 썸네일, 아바타 원형+단일 파일, Korean Local 실제 파일명·한국어 힌트/버튼/완료/오류/다시 시도, 시나리오별 기본 레이아웃, heic 확장자 오류, 미디어 혼합 상태(2 uploading·2 done·1 error)
  - **D. 상태 5종 (7)** — Drag Over 오버레이·강조 보더·스펙, Uploading 64/38/22, Complete 전부 100%, Error(용량+확장자)와 빨간 드롭존, Idle 복귀, 6개 시나리오 모두 Error 문구 표시
  - **E. 시뮬레이션 (12)** — Simulate Upload 진행→완료·피드, `R` 리플레이, Trigger Error, 개별 Retry(오류 해소→마지막 오류 후 Complete 전환), × 삭제, Clear Queue·빈 큐 안내, 상태 재선택 시 시드 재생성, reduced 시 즉시 완료
  - **F. 실제 로컬 파일 (11)** — 파일 입력으로 추가→완료, 외부 요청 0 유지, 확장자 거부(`.txt`), 용량 거부(2 MB 초과 jpg), 합성 `dragover` 오버레이 → `drop` 큐 추가→완료, `Enter`/`Space` 로 파일 선택창 열림
  - **G. 내보내기 (6)** — Tailwind/React 탭 내용, 복사(클립보드 === CSS), `dropzone.css` / `dropzone.tailwind.tsx` / `Dropzone.tsx` 다운로드(파일명·내용 일치)
  - **H. 프리셋·저장 (7)** — 저장/목록/localStorage, 상태·옵션 포함, 적용, 새로고침 복원, 프리셋 상태 렌더, 삭제
  - **I. 단축키 (5)** — `T` 테마+저장, `6`/`2`/`1` 시나리오, `C` 복사
  - **J. 반응형 (6)** — **18개 폭 × 4 레이아웃 = 72회** + **18개 폭 × 6 시나리오 = 108회** 가로 오버플로 0, **6 시나리오 × 4 레이아웃 × 6 룩 × 5 상태 = 720 조합** 1600×1028 스테이지 밖 잘림/내부 오버플로 0, 1024×900 스택 흐름, 390×844 1열·드롭존 폭, 390 split 1열 스택
  - **K. 테마 (3)** — 다크 적용·저장·새로고침 유지, 버튼 토글
  - **L. 최종 (2)** — 전 과정 콘솔·페이지 에러 0, 외부 요청 0
- 다운로드 산출물(기본 상태 기준): `dropzone.css` 15.4KB · `dropzone.tailwind.tsx` 7.9KB · `Dropzone.tsx` 22.6KB
- 단일 파일 크기: `index.html` 약 257KB (Inter · JetBrains Mono 서브셋 base64 포함)

## 디자인 메모
- 라이트 기준 `#e9ecf2` 캔버스 + 점 그리드 스테이지, 3열 300 / 가변 / 344 레이아웃(1600×1028), ≤1180px 세로 흐름, ≤760px 1열
- 스테이지의 가짜 앱 페이지 6종은 모두 `--dz-*` 토큰으로만 색을 칠해 룩 전환이 페이지·드롭존·큐까지 함께 따라옵니다
- 드롭존은 `min(var(--dz-radius), …)` 캡으로 radius 999(Pill)에서도 큐 행이 과하게 둥글어지지 않게 했고, 확장자 타일은 `data-kind`(pdf/doc/csv/img/media/other)별 색을 씁니다
- Grid 뷰(이미지 갤러리)는 `repeat(auto-fill, minmax(132px, 1fr))` 로 1600px 스테이지에서 5장이 한 줄에 놓이고, 오류 문구는 2줄 클램프로 표시합니다
