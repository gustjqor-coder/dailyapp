# Toast & Notification Studio

웹·앱용 **토스트 알림·스낵바·상단 배너**를 조합하고, 실제 앱 화면 위에서 띄워 온·오프·스택·호버 일시정지를 직접 확인한 뒤 **CSS · Tailwind · React TSX**로 내보내는 토스트 & 알림 스튜디오입니다.
외부 라이브러리·CDN·네트워크 요청이 전혀 없고, `index.html` 하나를 더블클릭해 `file://`로 열어도 그대로 동작합니다(Inter · JetBrains Mono 서브셋 인라인 내장).

## 핵심 기능

- **시나리오 프리셋 6종** (`1`–`6` 키)
  - **Success Save** — 체크 아이콘 · 초록 톤 · Bottom Right · 4s
  - **Action Undo** — Undo 실행 취소 · 뉴트럴 톤 · Bottom Left · 6s
  - **Upload Progress** — 업로드 진행 문구 · 인디고 톤 · Bottom Right · 8s
  - **Warning Quota** — 경고 삼각형 · 앰버 톤 · Top Right · 5s
  - **Error Retry** — 오류 · 레드 톤 · Bottom Center · **Persistent**
  - **Top Announcement Banner** — 560px 와이드 배너 · megaphone 아이콘 · Top Center · 7s
- **실제로 동작하는 인터랙티브 스테이지** — 'Nimbus' 앱 목업 캔버스(라이트/다크) 위에서
  - **위치 6종** — Top-Left / Top-Center / Top-Right / Bottom-Left / Bottom-Center / Bottom-Right
  - **Trigger Toast**(`Space`) · **Stack 3**(현재 시나리오 + 다음 두 시나리오) · **Clear All**
  - **자동 닫힘 프로그레스 바** — Duration `1.5–8s` 또는 `Persistent`, 토스트 위에 호버하면 타이머·프로그레스가 멈추고 헤더에 `⏸ PAUSED` 배지가 켜집니다
  - **닫기(×) · 액션 버튼 클릭 피드백** — 퇴장 애니메이션, 스낵 메시지, 스테이지 하단 이벤트 로그
  - **스태킹 모드** — `Expanded Gap`(간격을 두고 펼쳐 쌓기) vs `Collapsed Deck`(한 장만 앞에 두고 뒤로 12px씩 겹쳐 쌓기 · 스택에 호버하면 펼침), `Max Visible 1–5`
- **커스터마이징**
  - 제목 · 설명 · 액션 라벨 **실시간 편집** — 편집 중인 라이브 토스트에 즉시 반영(액션 라벨을 비우면 버튼이 사라짐)
  - 아이콘 6종(체크 · Undo · 업로드 · 경고 · 오류 · 공지) — 아이콘 선택이 톤 컬러도 함께 바꿉니다 + **아이콘 표시 토글**
  - **Border Radius**(4–24px) · **Padding**(8–22px) · **Gap**(4–20px) 슬라이더, **Wide banner**(560px) 토글
- **룩 6종** — Vercel Crisp · Linear Midnight · Soft Tint · Glass Frost · Neo-Brutal · Terminal Mono. 카드마다 실제 토큰이 적용된 미니 토스트 프리뷰가 있고, 클릭하면 스타일만 바뀌고 시나리오·문구는 유지됩니다.
- **모션 3종** — Slide + Spring(스프링 오버슈트 슬라이드) · Fade Scale · Pop Bounce. 내보내는 코드에는 `prefers-reduced-motion` 미디어쿼리가 항상 포함됩니다.
- **단일 출처 내보내기 3탭** — 스테이지 라이브 CSS와 모든 내보내기가 `buildToastCSS(S)` 하나에서 나옵니다.
  - **CSS** — `:root` 변수 · 톤별 `[data-tone]` 토큰 · `.toast-viewport` / `.toast-stack` 6개 위치 · `.toast` / `.toast__icon` / `.toast__body` / `.toast__action` / `.toast__close` / `.toast__progress` · `@keyframes toast-in-*` · `toast-out-*` · `toast-progress` · Collapsed Deck 규칙 · `@media (prefers-reduced-motion: reduce)` · 사용 예 주석
  - **Tailwind** — `tailwind.config.js` 커스텀 키프레임/애니메이션 + `toastTokens` 톤 토큰 + 임의값 유틸리티(`rounded-[14px]`, `p-[14px]`, `animate-toast-in`, `animate-toast-progress`) 기반 `Toast` / `ToastViewport` JSX
  - **React TSX** — `ToastStyles`(CSS 주입) · `ToastViewport` · `useToast` 훅(타이머·최대 개수 관리) + 현재 시나리오의 사용 예
  - 원클릭 복사 + `.css` / `.tailwind.tsx` / `.tsx` 다운로드
- **내 프리셋** — 이름을 붙여 최대 12개 저장·불러오기·삭제(`localStorage`). 스튜디오 상태(모든 컨트롤)·테마·스테이지 캔버스도 새로고침 후 복원되며, 손상된 저장값은 범위로 클램프됩니다.
- **스튜디오 UI** — 라이트/다크 테마(`T`), 1600×1028 3열(300 / 가변 / 340)에서 좌우 레일 내부 스크롤 없음, ≤1180px 세로 흐름(레일 2열), ≤760px 1열 + 412×560 모바일 캔버스. 가로 오버플로 0.

## 단축키

| 키 | 동작 |
| --- | --- |
| `T` | 라이트 / 다크 테마 |
| `1`–`6` | 시나리오 프리셋 적용 + 발사 |
| `Space` | 현재 시나리오로 토스트 발사 |
| `C` | 현재 코드 탭 복사 |

## 실행

```bash
cd dailyapp/apps/2026-12-21-toast-notification-studio
open index.html          # 또는 python3 -m http.server 8000
```

빌드 과정이 없습니다. 인터넷에 연결되지 않은 상태에서도 동작합니다.

## 검증

Playwright Chromium으로 1600×1028 · 1024×900 · 390×844에서 확인했습니다.

- 가로 오버플로 0 (1600→360 폭 스윕 16단계), 콘솔·페이지 에러 0, **외부 요청 0**(`file://` 동작), 내장 폰트 활성, 1600×1028에서 좌우 레일 내부 스크롤 0
- **143개 자동 체크 전부 통과** — 시나리오 6종(키·타일·문구·아이콘·톤·위치·와이드·Persistent·프로그레스), 위치 6종 앵커 좌표, 콘텐츠 실시간 편집(제목·설명·액션·아이콘 토글·아이콘 칩), Duration/프로그레스·Persistent·자동 닫힘·호버 일시정지/재개·× 닫기·액션 피드백·Stack 3·Clear All·Max Visible·Collapsed Deck(호버 펼침)·Wide banner, 룩 6종(라이브 CSS·계산 스타일), 모션 3종(진입/퇴장 `animation-name`), Radius/Padding/Gap 슬라이더, CSS/Tailwind/React TSX 내용·단일 출처 일치·JSX/괄호 균형·복사(클립보드 실값)·다운로드 파일 일치, 내 프리셋 저장/적용/삭제/새로고침 복원·손상된 `localStorage` 클램프, 테마·캔버스 토글과 영속성, 입력 중 단축키 차단, 반응형 1024/390
