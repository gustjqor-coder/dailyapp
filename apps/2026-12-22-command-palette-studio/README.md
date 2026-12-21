# Command Palette & Shortcut Studio

Raycast · Linear · Vercel · Notion 스타일의 **`⌘K` 커맨드 팔레트·키보드 단축키 UI**를 실제로 검색·이동·실행해 보면서 만들고, **CSS · Tailwind · React TSX**로 내보내는 Command Palette & Shortcut 스튜디오입니다.
외부 라이브러리·CDN·네트워크 요청이 전혀 없고, `index.html` 하나를 더블클릭해 `file://`로 열어도 그대로 동작합니다(Inter · JetBrains Mono 서브셋 인라인 내장).

## 핵심 기능

- **시나리오 프리셋 6종** (`1`–`6` 키)
  1. **Linear Issues** — 이슈 생성·담당자 지정·라벨/상태 서브메뉴·화면 이동·테마 변경 (13개 명령)
  2. **Raycast Launcher** — 앱 실행·시스템 제어·창 배치 서브메뉴·클립보드·테마
  3. **Vercel Deploy** — 배포·롤백 서브메뉴·빌드 로그·도메인·환경 변수·환경 전환
  4. **Notion Docs** — 페이지 열기 서브메뉴·블록 삽입·공유·워크스페이스
  5. **Figma Canvas** — 레이어·컴포넌트 삽입 서브메뉴·보기/확대·내보내기
  6. **E-Commerce Admin** — 주문·환불·고객·재고 서브메뉴·리포트
- **실제로 동작하는 인터랙티브 스테이지** — 시나리오별 미니 SaaS 앱 목업(라이트/다크 캔버스 토글) 위에 떠 있는 진짜 `⌘K` 팔레트
  - **실시간 퍼지/부분 매칭 필터** — 단어 시작·연속 일치 가점, 설명(desc) 매칭까지, **매칭 글자 `<mark>` 하이라이트**
  - **키보드 내비게이션** — `↑`/`↓`(순환) 선택, `Enter` 실행, 빈 검색어에서 `Backspace`로 서브메뉴 복귀, `Esc` 닫기, `⌘K`/`Ctrl+K` 토글, 스테이지의 `⌘K Open/Close` 버튼
  - **카테고리 그룹**(Quick Actions · Navigation · View · Preferences …)과 **아이콘 + 라벨 + 설명 + 키캡 단축키**(`C`, `G` `I`, `⇧` `⌘` `R` …)
  - **중첩 서브메뉴(Drill-down)** — 예: `Add label…` → Bug / Feature / Improvement / Docs, `Change theme…` → Light / Dark / System. 서브메뉴 행에 포커스하면 하단 **Submenu Peek** 미리보기, 진입 시 브레드크럼(`‹ Back / 라벨`) 표시, `Backspace`로 복귀
  - **실행 피드백** — 명령을 실행하면 팔레트가 닫히며 하단 **피드백 바**와 **최근 실행 이벤트 로그**(시간·메시지·`↵`/`click` 출처, 최근 3건)가 갱신됩니다. 테마 변경·사이드바 토글·리스트/보드 전환은 목업 앱에 실제로 반영됩니다
- **커스터마이징**
  - **룩 6종** — Linear Midnight · Raycast Glass · Vercel Crisp · Notion Paper · Arc Vivid · Terminal Mono. 카드마다 실제 토큰이 반영된 미니 프리뷰가 있고, 배경·전경·보더·선택·키캡·아이콘·그림자·폰트(Arc는 그라데이션, Terminal은 모노)가 팔레트와 라이브 CSS에 즉시 반영됩니다
  - **크기 & 형태** — Width(460–720px) · Border Radius(6–24px) · Backdrop Blur(0–24px) · Scrim Dim(0–70%) 슬라이더, Density(Compact / Default / Comfy)
  - **표시 토글 6종** — Show Shortcuts · Show Icons · Show Group Headers · Show Footer Hints · Show Descriptions · Nested Submenu Preview
  - **키캡 스타일 3종** — Raised(입체) · Flat(미니멀) · Outline(선형)
  - **모션 3종** — Spring Pop · Fade Lift · Crisp Snap(`prefers-reduced-motion` 포함)
- **항목 편집 & 명령 추가/삭제**
  - **검색 플레이스홀더**, 현재 활성(하이라이트) 항목의 **라벨·단축키**를 실시간 편집(`⇧⌘P`처럼 붙여 쓰면 `⇧` `⌘` `P` 토큰으로 파싱)
  - **+ Add command** — 활성 항목과 같은 그룹에 새 명령 추가 후 바로 선택, **Delete** — 활성 명령 삭제(서브메뉴 안에서는 해당 자식만 삭제, 최소 1개는 유지)
- **단일 출처 내보내기 3탭** — 스테이지 라이브 CSS와 모든 내보내기가 `buildPaletteCSS(S)` 하나에서 나옵니다.
  - **CSS** — `:root` 변수(`--cmdk-width`, `--cmdk-radius`, `--cmdk-blur`, `--cmdk-scrim-a`, 밀도·모션·색 토큰) · `.cmdk-backdrop` · `.cmdk-dialog` · `.cmdk-head`/`.cmdk-input`/`.cmdk-crumb` · `.cmdk-list` · `.cmdk-group`/`__label` · `.cmdk-item`(상태·아이콘·라벨·설명·`mark`) · `.cmdk-kbd` · `.cmdk-empty`/`.cmdk-peek`/`.cmdk-footer` · `@keyframes cmdk-fade-in`/`cmdk-fade-out`/`cmdk-in`/`cmdk-out` · `@media (prefers-reduced-motion: reduce)`
  - **Tailwind** — `tailwind.config.js` `extend`(cmdk 색 토큰, keyframes, animation) + 그 토큰·임의값 유틸리티(`w-[600px]`, `rounded-[14px]`, `backdrop-blur-[16px]`, `animate-cmdk-in`, `bg-cmdk-sel`)로 만든 `CommandPalette` JSX
  - **React TSX** — `PALETTE_CSS`(CSS 탭과 바이트 단위 동일) · `COMMANDS` · `fuzzy`/`getRows` · `useCommandPalette` 훅 · `<CommandPalette />` 실행형 컴포넌트
  - 원클릭 복사 + `.css` / `.tailwind.tsx` / `.tsx` 다운로드
- **내 프리셋** — 이름을 붙여 최대 12개 저장·적용·삭제(`localStorage`). 스튜디오 상태(모든 컨트롤·편집한 명령·플레이스홀더)·테마·스테이지 캔버스도 새로고침 후 복원되며, 손상된 저장값은 범위로 클램프됩니다.
- **스튜디오 UI** — 라이트/다크 테마(`data-theme`를 `<html>`에도 적용), 1600×1028 3열(300 / 가변 / 340)에서 좌우 레일 내부 스크롤 없음, ≤1180px 세로 흐름(스테이지 상단 + 레일 2열), ≤760px 1열. 가로 오버플로 0.

## 단축키

| 키 | 동작 |
| --- | --- |
| `⌘K` / `Ctrl+K` | 커맨드 팔레트 열기·닫기 |
| `↑` / `↓` | 팔레트 항목 선택 이동(순환) |
| `Enter` | 활성 항목 실행 / 서브메뉴 진입 |
| `Backspace` | 검색어 지우기, 빈 검색어에서 서브메뉴 복귀 |
| `Esc` | 팔레트 닫기 |
| `1`–`6` | 시나리오 프리셋 적용 |
| `T` | 라이트 / 다크 테마 |
| `R` | 팔레트 등장 모션 다시 재생 |
| `C` | 현재 코드 탭 복사 |

> 입력 필드에 포커스가 있을 때는 `1–6`·`T`·`R`·`C` 단축키가 입력을 방해하지 않습니다.

## 실행

```bash
cd dailyapp/apps/2026-12-22-command-palette-studio
open index.html          # 또는 python3 -m http.server 8000
```

빌드 과정이 없습니다. 인터넷에 연결되지 않은 상태에서도 동작합니다.

## 검증

Playwright Chromium으로 1600×1028 · 1024×900 · 390×844에서 확인했습니다.

- 가로 오버플로 0 (1600→360 폭 스윕 18단계), 콘솔·페이지 에러 0, **외부 요청 0**(`file://` 동작), 내장 폰트 활성, 1600×1028에서 좌우 레일 내부 스크롤 0
- **94개 자동 체크 전부 통과** — 기본 상태, 레일 잘림 없음, 퍼지 필터(`cr`·`cni`·desc 매칭)와 매칭 하이라이트, 빈 결과 상태, `↑`/`↓` 순환·`Enter`·`Backspace` 서브메뉴 복귀·`Esc`·`⌘K`/`Ctrl+K`·버튼 토글·배경 클릭, 클릭/Enter 실행과 피드백 바·이벤트 로그(3건 유지)·명령 효과(테마·사이드바·레이아웃), 시나리오 6종+숫자 키, 룩 6종(계산 색·그라데이션·라이브 CSS), 키캡 3종·모션 3종(+reduced-motion)·밀도 3종, 슬라이더 4종(치수·계산 스타일), 토글 6종, 플레이스홀더/라벨/단축키 편집·추가·삭제(서브메뉴 자식 포함), CSS/Tailwind/React TSX 단일 출처 일치(`PALETTE_CSS === CSS 탭`)·JSX/괄호 균형·복사(클립보드 실값)·다운로드 파일 일치, 상태 변경 후 3종 동시 반영, 내 프리셋 저장/적용/삭제/새로고침 복원·손상 JSON 클램프, 테마·캔버스 영속성, 입력 중 단축키 차단, 반응형 1024/390
