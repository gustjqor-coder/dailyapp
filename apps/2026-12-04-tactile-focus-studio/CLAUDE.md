# CLAUDE.md — Tactile Focus Studio

Claude Code로 이 앱을 이어서 확장할 때 읽는 문서입니다.

## 한 줄 요약

하드웨어 타이머처럼 생긴 **단일 파일 집중 타이머**입니다. SVG 다이얼 하나가 남은 시간·진행률·상태를 모두 보여 주고,
Web Audio로 틱·차임을 합성하며, 할 일과 세션 기록을 `localStorage`에 남깁니다.

## 실행

```bash
python3 -m http.server 8000      # 이 폴더에서
# http://localhost:8000/index.html
```

`file://`로 열어도 동작합니다(외부 요청 0건). 다만 브라우저에 따라 `localStorage`·오디오가 제한될 수 있어 로컬 서버를 권장합니다.

## 구조 (index.html 한 파일)

| 구역 | 위치 | 설명 |
| --- | --- | --- |
| `<style>` | 상단 | 폰트 `@font-face` → CSS 변수(라이트/다크) → 탑바 → 콘솔 그리드 → 프리셋/사운드 → 다이얼/컨트롤 → 할 일/로그 → 반응형 |
| `.topbar` | body | 브랜드 마크, 날짜, 테마 스위치 |
| `.panel-setup` | body | 프리셋 2×2 버튼(`.preset[data-min][data-id]`), `#minusBtn`/`#plusBtn`, Tick/Chime 토글 |
| `.panel-dial` | body | `#dialSvg`(눈금은 JS 생성), `#ringProgress`, `#ringKnob`, 상태 배지, `#timeDisplay`, `#startBtn`/`#resetBtn` |
| `.panel-today` | body | `#taskForm`/`#taskList`, `#statSessions`/`#statMinutes`, `#logStrip`, `#recentList`, `#logReset` |
| `<script>` | 하단 | 저장소 → 테마 → 다이얼 눈금 → 타이머 → 프리셋 → 키보드 → 오디오 → 할 일 → 기록 순서의 IIFE |

### 스크립트 지도

```
KEY / defaults        localStorage 키('tfs.v1')와 기본 상태
todayKey()            로컬 날짜 YYYY-MM-DD (자정 넘김 처리용)
load() / save()       상태 복원·저장. 손상된 값은 기본값으로 보정
applyTheme()          data-theme 속성 + 토글 라벨 + meta theme-color
buildTicks()          60개 눈금 SVG 생성 (5분마다 major)
formatTime(ms)        mm:ss (올림)
progress()            (duration - remaining) / duration
paint()               시간·진행률 링(dashoffset)·노브 좌표·탭 제목 갱신
setStatus(state)      ready | running | paused | done → 배지·버튼 라벨
start() / pause()     performance.now() 기준 endAt로 계산 (setInterval 100ms로 paint)
loop()                남은 초가 바뀔 때 틱 재생, 0이 되면 finish()
finish()              DONE 전환, 차임, 로그 push, 통계 갱신
reset()               남은 시간을 duration으로 되돌림
setDuration(min,id,name)  프리셋/커스텀 적용 (실행 중이면 정지)
ensureAudio/tone()    AudioContext 지연 생성 + 엔벨로프 합성
playTick(urgent)      초당 틱 (마지막 5초는 1500Hz)
playChime()           E5·B5·E6 + 배음, 0.16초 간격
renderTasks/addTask   할 일 CRUD (최대 5개, 48자)
renderStats()         세션 수·누적 분·막대(최근 14)·최근 목록(최근 3)
logReset              2단계 확인 후 로그 비움
```

## 상태 (localStorage `tfs.v1`)

```json
{
  "theme": "light",
  "tick": true,
  "chime": true,
  "durationMin": 25,
  "presetId": "25",
  "presetName": "POMODORO",
  "tasks": [{ "id": "t…", "text": "블로그 초안 다듬기", "done": false }],
  "log": [{ "min": 25, "at": 1764792600000 }],
  "day": "2026-12-04"
}
```

- `log`는 최대 60개까지 보관하고, `day`가 오늘과 다르면 **로그만** 비웁니다(할 일은 유지).
- 통계(세션 수·누적 분)는 저장하지 않고 `log`에서 매번 계산합니다. 값이 어긋날 일이 없습니다.
- 실행 중인 타이머 상태는 저장하지 않습니다. 새로고침하면 같은 길이의 `READY`로 돌아갑니다(의도된 동작).
- 스키마를 바꾸면 `defaults`와 `load()`의 보정 로직을 함께 고치고, 키를 `tfs.v2`로 올리세요.

## 디자인 토큰

`index.html` 상단 `:root`와 `html[data-theme="dark"]`에 모여 있습니다.

| 토큰 | 라이트 | 다크 | 용도 |
| --- | --- | --- | --- |
| `--paper` | `#F4F3EF` | `#161616` | 배경 |
| `--panel` / `--panel-alt` | `#F4F3EF` / `#EFEDE6` | `#1A1A19` / `#1F1F1E` | 패널·다이얼 면 |
| `--ink` | `#161616` | `#F4F3EF` | 본문·버튼 |
| `--line` / `--line-strong` | `#DBD7CB` / `#C3BEAF` | `#2C2C29` / `#3E3E39` | 1px 보더 |
| `--accent` | `#FF4D1C` | `#FF5A2A` | 포인트·진행률 |

버튼의 눌림은 `box-shadow: 0 4px 0 …` → `translateY(3px)` + `0 1px 0`으로 처리합니다.
새 버튼을 추가할 때도 이 패턴을 유지하면 장치감이 깨지지 않습니다.

## 확장 아이디어

1. **GitHub Pages 배포** — 이 폴더를 그대로 올리고 루트 `index.html`에서 링크. 서버 코드가 필요 없습니다.
2. **Notification API + Wake Lock** — 세션 종료를 탭 밖에서도 알리고, Screen Wake Lock으로 화면 꺼짐을 막기.
3. **Web Worker 타이머** — `setInterval` 대신 Worker에서 시간을 세어 백그라운드 스로틀링 영향 제거(`endAt` 계산은 그대로 유지).
4. **7일 히스토리** — `log`를 날짜별로 보관해 주간 막대 차트·연속 달성(streak) 표시.
5. **할 일 ↔ 세션 연결** — 시작 시 선택한 할 일에 세션 시간을 누적해 "이 일에 2시간 30분" 표시.
6. **사운드 선택** — 틱 음색(기계식/나무/무음)과 차임 코드(장3화음/단3화음)를 프리셋으로. `tone()`의 파라미터만 바꾸면 됩니다.
7. **PWA** — manifest + service worker로 홈 화면 설치, 오프라인 캐시.
8. **내보내기** — 오늘 기록을 CSV/Markdown으로 복사(기존 클립보드 패턴 재사용).
9. **테마 자동** — `prefers-color-scheme`을 따르는 `AUTO` 모드를 스위치 3단계로.
10. **커스텀 단축키** — `Space`/`R`/`1–4`를 설정 화면에서 재매핑.

## 설계 결정과 주의사항

- **외부 요청 0건 유지** — JetBrains Mono(latin, variable)는 OFL 1.1로 base64 임베드되어 있습니다. 폰트를 바꾸면 라이선스를 확인하고 `@font-face` 한 곳만 교체하세요.
- **타이머는 종료 시각 기준** — 남은 시간을 1초씩 빼지 않고 `endAt - performance.now()`로 계산합니다. 탭이 백그라운드로 가도 시간이 어긋나지 않습니다. 이 방식을 유지하세요.
- **오디오는 사용자 제스처 후** — `AudioContext`는 `start()`나 토글 클릭에서 처음 만듭니다. 자동 재생을 시도하면 브라우저가 차단합니다.
- **문구는 영어 라벨 + 한국어 설명** — 배지·버튼은 `READY`/`START` 같은 장치 라벨, 안내 문장은 한국어. 문구를 바꾸면 `aria-label`도 함께 갱신하세요.
- **접근성** — 시간은 `role="timer"`(스크린리더 폭주 방지), 상태 변화만 `aria-live="polite"`, 모든 아이콘 버튼에 `aria-label`이 있습니다.
- **모션 최소화** — `prefers-reduced-motion`에서 모든 전환이 꺼집니다. 새 애니메이션도 이 규칙 안에서 동작해야 합니다.
- **레이아웃** — 1180px·980px·640px에서 분기합니다. 980px 이하에서는 다이얼이 맨 위로 올라가고 프리셋이 4열 → 2열이 됩니다.
- **미리보기 갱신** — `preview.png`는 1600×1028(DPR 2) 스크린샷입니다. 디자인을 바꾸면 같은 크기로 다시 찍어 README 이미지도 교체하세요.
