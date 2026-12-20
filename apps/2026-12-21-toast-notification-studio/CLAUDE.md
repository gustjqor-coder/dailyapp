# CLAUDE.md — Toast & Notification Studio

Claude Code로 이어서 확장할 때의 구조 안내입니다. 빌드 도구는 없고 `index.html` 한 파일입니다.

## 파일 구조

```
index.html
├── <style>        디자인 토큰(:root / [data-theme="dark"]) · 3열 셸 · 좌측 레일(Scenario·Content·Position·Behavior·Live Stack) · 중앙 Stage(캔버스 목업 .canvas/.cw-*) · 우측 레일(Looks·Motion & Shape·My Presets·Export) · 스튜디오 .snack · 반응형
├── <body>         상단바 / 좌: Scenario(6) · Content(제목·설명·액션·아이콘 6칩+토글) · Position(6) · Behavior(Duration·Persistent·Stack·Max Visible·Wide) · Live Stack / 중앙: Stage(캔버스 토글·PAUSED·#canvas·#toastLayer) + 하단 Trigger/Stack 3/Clear All·이벤트 로그 / 우: Looks(6) · Motion & Shape · My Presets · Export
└── <script>       한 개의 실행 블록 (아래 섹션 번호대로 이어짐)
    ├─ 1     Basics — $, clamp, esc, snack, copyText, downloadFile, fmtBytes
    ├─ 2     TONES 5 · LOOKS 6(tokens(T)) · TOKEN_VARS · FONT_UI/MONO · ICONS 6 · PRESETS 6 · POSITIONS/POS_LABEL/POS_DIR · MOTIONS 3
    ├─ 3     buildToastCSS(s, live) — 단일 출처 CSS 생성기 (스테이지 라이브 주입 + CSS 탭 + React TOAST_CSS)
    ├─ 4     토스트 런타임 — fireToast / dismissToast / pause·resume / clearAll / stack3 / onStackClick / refreshLiveToast
    ├─ 5     exportTailwind / exportReact / codeOf
    ├─ 6     cleanState / serialState · S · uiCode · LAST_FIT
    ├─ 7     fitStage / applyLiveCSS / syncStage
    ├─ 8     buildScnGrid / buildIconChips / buildPosGrid / buildLookGrid · reflect · afterChange
    ├─ 9     Actions — applyPreset / applyLook / setMotion / setPosition / setStack / setCanvas / setIcon … · 내 프리셋 · copyCode / downloadCode · saveSoon · toggleTheme
    ├─ 10    wire() — 이벤트 · 단축키 · ResizeObserver
    └─ 11    init() · window.__tns 테스트 훅
```

## 파이프라인 (단일 출처)

```
S (state: preset, title, msg, action, icon, tone, wide, duration, persistent, position, stack, maxVisible, look, motion, radius, padding, gap, showIcon, canvas)
  └─ tokensFor(S, tone) → LOOKS[S.look].tokens(TONES[tone])  : bg/fg/muted/border/borderW/shadow/blur/accent/icon*/action*
        │
        ├─ buildToastCSS(S, live=true)  → #liveToastCss <style> (셀렉터에 #toastLayer 접두, position:absolute)
        ├─ buildToastCSS(S, live=false) → CSS 탭 (보이는 셀렉터 · :root · 사용 예 주석)
        ├─ exportReact(S)               → TOAST_CSS 템플릿 안에 buildToastCSS(S,false) 그대로 + useToast/ToastViewport
        └─ exportTailwind(S)            → tokensFor 톤 표 + tailwind.config 키프레임 + animate-toast-* JSX

스테이지 토스트 DOM   #toastLayer .toast-viewport[data-pos] > .toast-stack[data-pos][data-stack] > .toast[data-tone] (최신이 firstChild)
```

- **스테이지와 내보내기가 같은 CSS를 씁니다.** `reflect → afterChange → syncStage → applyLiveCSS`가 `buildToastCSS(S, true)`를 계산해 문자열이 바뀔 때만 `<style id="liveToastCss">`에 넣습니다. 즉 스테이지에서 보이는 모양 = CSS 탭에서 복사되는 규칙입니다.
- **`live` 모드 차이**: 루트 셀렉터 `#toastLayer`, 모든 셀렉터에 `#toastLayer ` 접두, `.toast-viewport`가 `position:fixed;z-index:9999` 대신 `position:absolute`. 사용 예 주석은 붙지 않습니다.
- **`:root` 토큰은 neutral 기준**이고, `${P}.toast[data-tone="…"]` 블록에는 neutral과 달라지는 변수만 차례로 덧붙습니다(Soft Tint는 bg/fg/muted/action까지, Terminal Mono는 shadow/accent/icon/action, Neo-Brutal은 iconBg/accent).
- **모션**: `.toast.is-entering`은 `animation: toast-in-<motion> var(--toast-enter-dur) … backwards`, `.is-leaving`은 `toast-out-<motion> … forwards`. fill-mode가 `backwards`라 진입 애니메이션이 끝나면 CSS 규칙(특히 Deck의 nth-child transform)이 그대로 적용됩니다. 퇴장은 JS가 `animationend`(또는 `exitMs+140ms` 폴백)로 DOM에서 제거합니다.
- **Collapsed Deck**은 순수 CSS입니다: `.toast-stack[data-stack="deck"]`이 `display:grid`가 되고 모든 `.toast`가 `grid-area:1/1`에 겹친 뒤 `--deck-shift`(nth-child 1–5)·`--deck-dir`(top=+1 / bottom=-1)로 `translateY(shift×12px) scale(1−shift×.05)`. 스택에 `:hover`하면 `display:flex`로 펼쳐집니다.

## 주요 함수 / 상수

| 함수 / 상수 | 역할 |
| --- | --- |
| `TONES` | 5개 톤(success·info·warning·error·neutral)의 색 세트: `c` 라이트 액센트, `cl` 다크 액센트, `soft*` Soft Tint용 4색, `term` Terminal Mono용 형광색 |
| `LOOKS[i].tokens(T)` | 룩별 토큰 함수. 새 룩은 `tokens` 객체 한 개만 추가하면 프리뷰·스테이지·3종 내보내기가 자동으로 따라옵니다 |
| `TOKEN_VARS` | `[CSS 변수, 토큰 키]` 목록 — `:root` 출력과 톤 diff 계산에 공용 |
| `PRESETS` | 시나리오 6종: 이름·문구·액션·아이콘·톤·위치(`pos`)·`dur`·`persist`·`wide`. `applyPreset()`은 이 값들만 복사하고 룩·모션은 유지 |
| `MOTIONS` | `spring`(520/220ms) · `fade`(280/200ms) · `pop`(480/180ms) — duration·easing·`enterMs/exitMs` |
| `buildToastCSS(s, live)` | CSS 생성기. 순서: `:root` 변수 → 톤 블록 → viewport(6 위치) → stack(정렬·`--tx/--ty`) → toast 카드/아이콘/본문/액션/닫기 → progress → 모션 클래스·keyframes → deck → reduced-motion → (export) 사용 예 |
| `fireToast(data, src)` | 토스트 DOM 생성·타이머 시작·`toasts.unshift`·maxVisible 초과분 제거. `src==='current'`면 `liveId`로 지정해 편집 내용이 라이브 토스트에 반영 |
| `dismissToast(id, reason)` | `rec.leaving=true`, `.is-leaving` 추가, 타이머 정리, `removeNow` 예약 |
| 마우스 이벤트 | `mouseenter`에서 남은 시간 계산 후 `clearTimeout` + `.is-paused`, `mouseleave`에서 `setTimeout(remaining)` 재개 |
| `refreshLiveToast()` | 제목·설명·액션·아이콘·톤·wide를 라이브 토스트 DOM에만 다시 반영(진행 바 애니메이션 재시작 없음) |
| `stack3()` | 현재 시나리오 + `PRESETS`의 다음 두 항목을 160ms 간격으로 발사 |
| `exportTailwind(s)` | `module.exports` 키프레임/애니메이션 + `toastTokens` + `Toast`/`ToastViewport` JSX(임의값 유틸리티) |
| `exportReact(s)` | `TOAST_CSS`(buildToastCSS 결과) + `ToastStyles` + `ToastViewport` + `useToast(limit)` 훅 + 사용 예 |
| `cleanState(raw)` | localStorage·프리셋·`setState`의 관문. 모든 필드를 범위/허용값으로 클램프 |
| `fitStage()` | `#canvas`의 비스케일 크기(960×660, 모바일 412×560)를 읽어 `scale()`, `#fitBox` 크기 설정(최대 1.04) |
| `syncStage()` | `viewport/stack`의 `data-pos`·`data-stack`, `#canvas[data-canvas]`, maxVisible 초과 제거, 라이브 CSS 갱신 |
| `reflect()` | 타일·세그·슬라이더·출력값·룩 카드·코드 탭·코드 박스·Summary·메타 텍스트 동기화(톤이 바뀔 때만 룩 카드 재생성) |
| `window.__tns` | 테스트 훅: `state, setState(patch, fire), applyPreset, applyLook, setPosition, setStack, setMotion, setCanvas, setIcon, fireCurrent, firePreset, stack3, clearAll, clearAllInstant, toasts(), count(), code(kind), css(), liveCss(), presets, savePreset, applySavedPreset, deleteSavedPreset, toggleTheme, toggleTab, downloadCode, fit, evt` |

## 상태 모델

- 키: `localStorage['tns.state.v1']`(120ms 디바운스 `saveSoon` + `pagehide`), `tns.presets.v1`(최대 12), `tns.theme.v1`(`<head>` 인라인 스크립트가 첫 페인트 전에 복원).
- `applyPreset(id, fire?)`은 문구·아이콘·톤·위치·duration·persistent·wide를 프리셋에서 복사합니다. 타일 클릭/숫자 키는 `fire=true`로 기존 토스트를 지우고 70ms 뒤 새로 발사하며, `__tns.applyPreset(id, false)`는 발사 없이 적용합니다.
- `applyLook(i)`는 `look`만, `setIcon(name)`은 `icon`과 그에 맞는 `tone`을 바꿉니다. 룩 카드 프리뷰는 현재 톤으로 다시 그려집니다.
- 저장된 프리셋은 `{ name, state }` 형태이고 적용 시 `cleanState`를 거쳐 `S`를 통째로 교체합니다.

## 주의

- **progress 지속시간**: export CSS의 `--toast-duration`은 `:root`에 있지만, 라이브 토스트는 생성 시 인라인 `style="--toast-duration: 6.0s"`를 함께 받아 발사 당시 duration을 유지합니다. 그래서 duration 슬라이더를 움직여도 라이브 CSS가 다시 주입되지 않습니다.
- **entry 애니메이션 중에는 transform/scale이 진행 중**이라 위치·크기 자동 검증 시에는 520ms(또는 `MOTIONS[m].enterMs`) 이후를 측정해야 합니다.
- **deck nth-child**: DOM은 최신 토스트가 `firstChild`이고 `.toast-stack[data-pos^="bottom"]`이 `column-reverse`라서 최신 토스트가 항상 하단(또는 상단) 가장자리에 붙습니다. deck 모드에서는 최신이 `--deck-shift:0`, 오래된 토스트가 뒤로 밀립니다.
- **Tailwind 출력의 톤 색**은 `toastTokens` 객체를 `style`로 넘기고, 레이아웃·모양·애니메이션은 임의값 유틸리티(`rounded-[14px]`, `p-[14px]`, `animate-toast-in`, `animate-toast-progress`)로 표현합니다. `toastTokens`는 별도 파일 `toast-tokens.ts`로 안내합니다.
- **React TSX**의 `TOAST_CSS`는 템플릿 리터럴입니다. 내보낸 CSS 안에는 백틱이나 `${`가 없어야 합니다(주석 포함).
- **아이콘 마크업**: `ICONS` 값은 `<svg>` 속성 없이 내부 태그만 들어 있고 `fill="none" stroke="currentColor"`는 래퍼(`iconSVG` · `iconJsx`)가 붙입니다. JSX에서도 안전하도록 dash 속성(`stroke-width` 등)을 쓰지 않습니다.
- **스테이지 레이아웃**: 1600px에서 `.main`은 `300px / 1fr / 340px`이며 좌우 레일 내부 스크롤이 없어야 합니다. 레일에 항목을 추가하면 `.rail`의 `scrollHeight > clientHeight`를 확인하세요.
- **모바일 캔버스**: ≤760px에서는 `.canvas`가 412×560으로 줄고 사이드바·차트 카드가 숨겨집니다. `fitStage()`는 `offsetWidth`를 읽으므로 미디어쿼리만 바꾸면 자동으로 맞춰집니다.
- **Playwright**: 클립보드는 `context.grant_permissions(['clipboard-read','clipboard-write'])`, 다운로드는 `page.expect_download()`. `pagehide`의 `saveNow`가 `tns.state.v1`을 덮어쓰므로 손상된 저장값 테스트는 `Storage.prototype.setItem`을 잠시 막고 reload해야 합니다.
- **반응형**: 1600px 3열 → ≤1180px 세로 흐름(스테이지 68vh, 레일 2열) → ≤760px 1열.

## 다음 확장 아이디어

- **시나리오 추가**: `PRESETS`에 항목 하나 넣고 `ICON_CHIPS`/`ICONS`에 아이콘만 더하면 타일·숫자 키(`1–7`)·Stack 3 순환이 자동으로 따라옵니다.
- **룩 추가**: `LOOKS`에 `tokens(T)` 함수 하나만 추가(예: Apple Inset, Material 3 Tonal, Retro OS)하면 프리뷰 카드·내보내기 3탭에 모두 반영됩니다.
- **타이머 제어 확장**: `fireToast` 레코드에 남은 시간이 있으므로 "모두 일시정지 / 재개" 버튼이나 진행률 % 표시를 붙이기 쉽습니다.
- **내보내기 확장**: Vue SFC · Svelte · HTML+CSS 한 파일 다운로드, `aria-live` 정책 선택(polite/assertive), Sonner/React Hot Toast 래퍼 어댑터 생성.
- **스택 애니메이션**: 오래된 토스트가 제거될 때 남은 토스트가 부드럽게 전진하도록 FLIP 애니메이션(Web Animations API) 추가.
- **공유**: 현재 상태를 URL 해시에 담아 프리셋 퍼머링크 만들기, 스테이지 PNG 2× 저장.
