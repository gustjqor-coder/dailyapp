# CLAUDE.md — IPO & Yield Desk 이어서 개발하기

Claude Code(또는 다른 편집자)가 이 앱을 이어서 키울 때 필요한 구조·계산식·확장 지점을 정리한 문서입니다.
앱은 **단일 `index.html`** 입니다. 빌드 도구도, 런타임 의존성도, 외부 요청도 없습니다.

```bash
cd apps/2026-12-06-ipo-yield-desk
python3 -m http.server 8000     # http://localhost:8000
# 또는 index.html 더블클릭 (file://에서도 동작)
```

---

## 1. 파일 구조

```
2026-12-06-ipo-yield-desk/
├── index.html   # 앱 전체 (CSS + 마크업 + JS, 약 204KB — Inter/JetBrains Mono latin 서브셋 base64 포함)
├── preview.png  # 대표 상태 스크린샷 (1600×1028 @2x)
├── README.md    # 사용자용 소개·계산식
└── CLAUDE.md    # 이 문서
```

### index.html 안의 순서

| 위치 | 내용 |
| --- | --- |
| 1–14행 | 메타, OG 태그, 데이터 URI 파비콘 |
| 15–30행 | `@font-face` 2종 (Inter latin, JetBrains Mono latin, base64) |
| 30–112행 | 디자인 토큰 `:root` / `[data-theme="light"]`, 리셋, 타이포 |
| 113–526행 | 레이아웃: 상단바 → `.desk` 3열(입력 / 메인 / 사이드) → 푸터, 반응형, 인쇄 |
| 529–860행 | 마크업. 6개 패널: `01 청약 조건` `02 상장일 시나리오` `03 손익 구조` `04 포지션 요약` `05 저장 & 비교` `06 메모` |
| 862–1766행 | `<script>` IIFE 하나 |

### JS 섹션 지도

```
const STORE, SCN, DEFAULTS     저장 키, 시나리오 10구간, 기본값
format                          num/clamp/won/signedWon/pct/compact/timeAgo
calc(s)                         순수 계산 함수 — 모든 수치의 단일 출처
netAt/realRocAt/rocAt           시나리오별 파생값
el                              id로 잡은 DOM 참조 (배열로 선언)
load/persist                    localStorage (예외는 조용히 무시)
applyTheme                      data-theme 전환 + 아이콘/메타
syncInputs(m)                   상태 → 입력 필드 (프로그램적 변경 시에만)
animate/stopTween               숫자 트윈 (슬라이더·프리셋 전환)
render(fast)                    전체 렌더 — fast면 트윈 없이 즉시
renderMatrix(m)                 시나리오 표 innerHTML 재생성
paintRange(m)                   슬라이더 트랙 그라디언트
renderChart(m)                  SVG 차트 (viewBox = 실제 픽셀, ResizeObserver로 재렌더)
onChartMove/onChartLeave        차트 hover 크로스헤어·툴팁
renderSaved/renderCompare       저장 목록, 비교 카드
bindMoney/bindNumber            입력 바인딩 (금액은 콤마 포맷)
이벤트 블록                      프리셋·모드·기준·테마·표 행·저장·메모
window.__desk                   검증용 핸들 (state/calc/set/setScenario/saved)
```

## 2. 데이터 모델

`state` 하나가 앱의 전부입니다.

```js
{
  name, price, mode: 'cash'|'qty', cash, qty, unit,
  margin,            // 증거금률 %
  equal, ratio,      // 균등 배정 주수, 비례 경쟁률(:1)
  fee, useInterest, rate, days,
  basis: 'floor'|'round',   // 비례 배정 처리
  scenario,          // 현재 상장일 수익률 %
  memo
}
```

`localStorage['ipoYieldDesk.v1']`에는 `{ state, saved[], theme }`를 저장합니다.
`saved[]` 항목은 `{ id, inputs, memo, savedAt }`이고 `inputs`는 `state`의 입력 필드 스냅샷입니다.

## 3. 계산 규칙 (바꿀 때 반드시 같이 고칠 곳)

`calc(s)`가 유일한 계산 지점입니다. 화면·표·차트·비교 카드 모두 이 결과를 씁니다.

- 가용 현금 역산: `floor(cash / (price × margin))` → 청약 단위로 내림
- 직접 입력 수량도 청약 단위로 내림 (`Math.floor(qty / unit) * unit`)
- 비례 배정: `qty / ratio` → `basis`에 따라 내림 또는 사사오입
- 투입 현금: `max(증거금, 배정 대금) + 수수료 + 이자`
- 순손익: `배정주수 × 공모가 × r − 수수료 − 이자` (증거금은 돌려받으므로 비용이 아님)
- 손익분기: 상승률 `(수수료+이자) / 배정 대금`, 배정주수 `ceil((수수료+이자) / (공모가 × r))`
- `alloc === 0`이면 손익분기 값은 `null` → UI에서 `—`

## 4. 손대기 쉬운 지점

| 하고 싶은 것 | 위치 |
| --- | --- |
| 시나리오 구간 추가/변경 | `SCN` 배열 (r, badge, tone) — 표는 자동, 차트 x축 눈금은 `xTicks` |
| 기본값 변경 | `DEFAULTS` (가용 현금 1,000만 · 공모가 16,500 · 경쟁률 1,200) |
| 프리셋 추가 | 마크업 `.presets`의 `data-price` / `data-cash` 버튼 + `render()`의 chip 활성화 로직 |
| 색·타이포 | `:root` 토큰만 바꾸면 라이트/다크 모두 반영 (`--up`, `--down`, `--accent`) |
| 차트 여백·높이 | `renderChart`의 `padL/padR/padT/padB`, CSS `#chart{height}` |
| 저장 개수 | `saveBtn` 핸들러의 `saved.length > 8`, 비교 상한 3 |
| 모바일 표 | `@media (max-width:700px)` — 카드형 전환, 3·6번째 열 숨김 |

## 5. 확장 아이디어

1. **청약 일정 연동** — 종목명 옆에 청약 시작/환불/상장일을 넣고, 환불일 기준 이자 일수를 자동 계산
2. **계좌별 분산** — 가족 계좌 수를 입력해 균등 배정 × N, 증거금 합계, 계좌별 수익률 비교
3. **실제 공시 데이터** — 38커뮤니케이션/증권사 공모주 API를 붙여 경쟁률·균등 배정 기본값 채우기 (지금은 완전 오프라인)
4. **세금 반영** — 배정 대금·양도차익 기준 세금 옵션, 해외/국내 구분
5. **시나리오 저장** — 표의 여러 행을 체크해 "최악/기본/최선" 요약 카드 만들기
6. **CSV/이미지 내보내기** — 계산 결과를 표로 저장, 스크린샷 공유
7. **몬테카를로** — 경쟁률을 범위로 입력해 배정 주수 분포와 기대 수익률 계산
8. **미니 차트 개선** — 비용 차감 전/후 비교를 토글로, 배정 0주일 때의 안내 강화

## 6. 검증 팁 (Playwright)

```python
page.evaluate("() => window.__desk.calc()")            # 계산 결과 JSON
page.evaluate("() => window.__desk.set({price: 2000})") # 상태 주입 (저장 포함)
page.evaluate("() => window.__desk.setScenario(100)")   # 슬라이더 이동
```

- 콘솔 에러 0, 외부 요청 0(`file://` 포함)을 확인하세요.
- 1600×1028 · 1024×900 · 390×844에서 `document.documentElement.scrollWidth === innerWidth` 확인.
- 금액 입력은 `type="text"` + 콤마 포맷입니다. `page.fill()`은 값만 넣고 `input` 이벤트가 포맷을 적용합니다.

## 7. 접근성·동작 메모

- 표 행은 `tabindex="0"` + `Enter`/`Space`로 선택 가능
- 슬라이더는 네이티브 `input[type=range]` — 방향키로 1%p 이동, `aria-valuetext`에 순손익 포함
- `prefers-reduced-motion`에서 모든 전환 최소화
- 다크/라이트 모두 WCAG AA 본문 대비를 목표로 토큰을 잡았습니다 (`--dim`은 보조 텍스트용)
