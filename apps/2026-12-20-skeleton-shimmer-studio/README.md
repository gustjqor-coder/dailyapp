# Skeleton & Shimmer Studio

UI 로딩 상태를 위한 **스켈레톤 레이아웃**과 **쉬머·펄스 모션**을 설계하고, **Skeleton ↔ Loaded** 전환으로 로딩 전후를 비교한 뒤 **CSS · Tailwind · React TSX**로 내보내는 스켈레톤 & 쉬머 스튜디오입니다.
외부 라이브러리·CDN·네트워크 요청이 전혀 없고, `index.html` 하나를 더블클릭해 `file://`로 열어도 그대로 동작합니다.

## 핵심 기능

- **프리셋 레이아웃 6종** (`1`–`6` 키)
  - **Route / Place Card** — 썸네일 + 제목·서브 + 칩 + 버튼 (모바일 카드)
  - **Feed / Article List** — 아바타 + 메타 + 본문 3줄 × 3행
  - **KPI & Chart Tile** — 라벨·증감 칩 + 큰 수치 + 10칸 바 차트 뼈대
  - **Profile & Settings** — 배너 + 아바타 + 폼 필드 3개 + 저장 버튼
  - **Data Table** — 제목·필터 칩 + 헤더 + 5행 × 4열
  - **Split Detail** — 좌측 미디어 + 우측 정보·액션
- **블록 커스텀 편집** — 현재 레이아웃에 쓰인 블록(Avatar · Media · Title · Text Lines · Pill/Chip · Button)을 고르고 **줄 수**(본문 줄 수 · 폼 필드 수 · 행 수 · 버튼 수 · 칩 수) · **너비 %** · **모서리 반경** · **간격**을 슬라이더로 조절합니다. 미리보기의 뼈대를 직접 클릭해 블록을 선택할 수 있고, `기본값` 버튼으로 되돌립니다.
- **Skeleton ↔ Loaded 전환** — `Space` 또는 헤더 토글로 스켈레톤과 실제 콘텐츠(장소 카드 · 피드 · 대시보드 · 프로필 · 주문 테이블 · 여행 상세)를 오가며 로딩 전후 레이아웃을 비교합니다. `Replay`는 Skeleton → 1.2초 → Loaded 로딩을 재생합니다.
- **모션**
  - **Shimmer Sweep** — 대각선 광택이 3배 넓이 그라데이션 타일을 가로질러 이동
  - **Pulse** — 부드러운 호흡(opacity `1 ↔ .42`)
  - **Static** — 애니메이션 없음
  - 속도 `0.8–3.0s`, 각도 `-45°–45°`(그라데이션 `45–135deg`), 하이라이트 폭 `8–48%`
  - **`prefers-reduced-motion` 시뮬레이션 토글** — 켜면 미리보기 애니메이션이 멈추고 배지가 표시됩니다. 내보내는 코드에는 미디어쿼리가 항상 포함됩니다.
- **서피스 & 컬러** — Light · Dark · Lavender · Warm · Slate 프리셋 5종 + 베이스/하이라이트 HEX·컬러피커 직접 편집. 베이스 색 명도에 따라 라이트/다크 서피스(카드 배경·잉크)가 자동 전환됩니다.
- **룩 프리셋 6종** — Paper Shimmer · Midnight Sweep · Iris Glow · Soft Pulse · Warm Breath · Mono Static. 카드마다 실제로 애니메이션되는 미니 스켈레톤이 있고, 클릭하면 모션·컬러만 적용되고 레이아웃·블록 값은 유지됩니다.
- **내 프리셋** — 이름을 붙여 최대 12개 저장·불러오기·삭제(`localStorage`). 스튜디오 상태·테마도 새로고침 후 복원됩니다.
- **내보내기 3탭 (단일 출처)** — 모든 출력이 같은 블록 트리(`buildLayoutTree`)와 모션 설정에서 생성됩니다.
  - **CSS** — `:root` 변수 + `.sk-bone` + `@keyframes sk-shimmer`(또는 `sk-pulse`) + `@media (prefers-reduced-motion: reduce)` + 블록 파라미터 주석
  - **Tailwind** — `tailwind.config.js` 커스텀 키프레임/애니메이션 + 임의값 유틸리티(`w-[72%]`, `[background-image:linear-gradient(...)]`, `motion-reduce:animate-none`) + 컴포넌트 JSX
  - **React TSX** — `SkeletonStyles`(`<style>` 주입) + `Bone` 컴포넌트 + 선택한 레이아웃의 `RouteCardSkeleton` 등 TSX
  - 원클릭 복사 + `.css` / `.tsx` 다운로드
- **스튜디오 UI** — 라이트/다크 테마(`data-theme`), 1600px 3열(304 / 가변 / 356) → 1180px 이하 세로 흐름 → 760px 이하 1열, 가로 오버플로 0. 좌측 레일 하단 Summary에 뼈대 수·레이아웃 크기·모션 주기를 표시합니다.

## 단축키

| 키 | 동작 |
| --- | --- |
| `T` | 라이트 / 다크 테마 |
| `1`–`6` | Route · Feed · KPI · Profile · Table · Split |
| `Space` | Skeleton ↔ Loaded 전환 |
| `C` | 현재 코드 탭 복사 |

## 실행

```bash
cd dailyapp/apps/2026-12-20-skeleton-shimmer-studio
open index.html          # 또는 python3 -m http.server 8000
```

빌드 과정이 없습니다. 인터넷에 연결되지 않은 상태에서도 폰트(Inter · JetBrains Mono)까지 인라인으로 동작합니다.

## 검증

Playwright Chromium으로 1600×1028 · 1024×900 · 390×844에서 확인했습니다.

- 가로 오버플로 0 (1400·1240·1180·1024·900·760·600·480·390·360 폭 스윕), 콘솔·페이지 에러 0, **외부 요청 0**(`file://` 동작)
- **147개 자동 체크 전부 통과** — 레이아웃 6종(블록 탭·뼈대 수·Loaded 카드·fit), 블록 슬라이더(줄 수·너비·반경·간격 + 레이아웃별 의미: 폼 필드 수·행 수·버튼 수·막대 간격), 미리보기 클릭 블록 선택, 모션 3종·속도/각도/하이라이트 폭·reduced-motion 시뮬레이션, 서피스 5종·HEX 유효성·자동 다크 서피스, 룩 6종, 프리셋 저장/새로고침 복원/적용/삭제·손상된 localStorage 클램프, Skeleton↔Loaded·Space·Replay, CSS/Tailwind/React TSX 코드 내용·복사(클립보드 실값)·다운로드 파일 일치·JSX 태그 균형, 테마·단축키, 반응형
