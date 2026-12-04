# Motion & Spring Lab

UI 모션을 만드는 스튜디오입니다. 큐빅 베지어 제어점을 직접 끌거나, 스프링의 강성 · 감쇠 · 질량을 돌려 곡선을 만들고, 실제 컴포넌트 4종에 바로 적용해 본 뒤 CSS · Keyframes · Tailwind 코드로 복사합니다.

- **Day 03 / 2026-12-05** · [Daily Apps](https://github.com/gustjqor-coder/dailyapp)
- 빌드 없음 · 의존성 없음 · `index.html` 하나로 실행 (폰트는 latin 서브셋을 파일 안에 내장)

---

## 열기

```bash
git clone https://github.com/gustjqor-coder/dailyapp.git
cd dailyapp/apps/2026-12-05-motion-spring-lab
open index.html          # 또는 python3 -m http.server 8000
```

`file://`로 열어도 모든 기능이 동작합니다. 네트워크 요청은 한 번도 나가지 않습니다.

---

## 무엇을 하는 도구인가

### 01 · Easing — 두 가지 모델

| 모드 | 조작 | 결과 |
| --- | --- | --- |
| **Cubic-Bezier** | 그래프 위의 제어점 P1 · P2 드래그 (또는 포커스 후 방향키) | `cubic-bezier(x1, y1, x2, y2)` · 시간 80–1800ms · 지연 0–600ms |
| **Spring Physics** | Stiffness 40–900 · Damping 8–90 · Mass 0.2–4 | 감쇠 응답 곡선과 `linear(...)` 40스톱, 정착 시간 자동 계산 |

- 스프링은 **해석해**(감쇠 조화 진동자)로 그립니다. 감쇠비 `ζ = c / (2·√(m·k))`가 1보다 작으면 목표를 지나쳤다 돌아오고, 1이면 임계 감쇠, 1보다 크면 오버슈트 없이 느리게 붙습니다.
- 정착 시간은 목표에서 0.15% 안으로 들어온 뒤 30ms를 더한 값이며, 그 시간이 그대로 CSS duration이 됩니다.
- 지표 패널에서 `ζ`, 오버슈트 %, 정착 시간을 실시간으로 확인할 수 있습니다.
- 큐빅 베지어는 브라우저가 보간하고, 스프링은 같은 곡선을 40개 스톱으로 샘플링해 `linear()`로 근사합니다.

### 02 · Stage — 실제 컴포넌트 4종

| # | 컴포넌트 | 트리거 | 움직임 |
| --- | --- | --- | --- |
| 01 | **Card Lift & Scale** | hover / play | `translateY(-10px) scale(1.02)` + 글로우 |
| 02 | **Modal · Sheet Pop** | OPEN / play | `translateY(110%) scale(.96)` → 제자리, 스크림 페이드 |
| 03 | **Pill Tab Indicator** | 탭 클릭 / play | 인디케이터가 탭 사이를 이동 |
| 04 | **Tactile Button Press** | PRESS / play | 눌림 `translateY(3px) scale(.965)` + 링 확산 |

- **Ghost 비교**: 점선으로 표시된 고스트가 같은 거리를 `linear`로 이동합니다. 곡선이 만드는 가속 · 오버슈트를 눈으로 바로 비교할 수 있습니다. GHOST 버튼으로 끕니다.
- **Transport**: 재생/일시정지, 스크럽 슬라이더로 애니메이션을 프레임 단위로 되감아 볼 수 있고, LOOP로 반복합니다.
- **Easing map**: 같은 시간 간격의 32개 막대로 진행률을 그린 그래프입니다. 막대가 몰리는 곳이 빠른 구간, 벌어지는 곳이 느린 구간입니다.

### 03 · Presets

| 이름 | 모델 | 값 |
| --- | --- | --- |
| Apple Spring | spring | k 380 · c 30 · m 1 |
| Snappy UI | spring | k 620 · c 42 · m 1 |
| Elastic Pop | spring | k 300 · c 14 · m 0.9 |
| Material Expressive | bezier | 0.34, 1.56, 0.64, 1 |
| Gentle Ease-Out | bezier | 0.16, 1, 0.30, 1 |
| Studio Crisp | bezier | 0.22, 0.61, 0.36, 1 |

### 04 · Export — 원클릭 복사

- **CSS**: `:root` 변수 + `.card` transition + hover 상태
- **KEYFRAMES**: 진행률을 13개 프레임에 구워 넣은 `@keyframes` (linear 타이밍)
- **TAILWIND**: arbitrary value 한 줄 (`ease-[linear(...)] duration-[...]`)

COPY 버튼은 클립보드에 넣고 토스트로 확인해 줍니다.

---

## 단축키

| 키 | 동작 |
| --- | --- |
| `Space` | 재생 / 일시정지 |
| `B` / `S` | Cubic-Bezier / Spring 모드 |
| `G` | 고스트 비교 켜기·끄기 |
| `T` | 라이트 / 다크 |
| `1`–`6` | 프리셋 선택 |

---

## 디자인 메모

- 다크를 기본으로 한 계측기(instrument) 톤: 1px 헤어라인, 정밀 그리드, 모노스페이스 마이크로 라벨.
- 모드에 따라 강조색이 바뀝니다 — 스프링은 라임, 베지어는 인디고. 같은 화면에서 두 모델이 시각적으로 구분됩니다.
- 라이트 테마는 같은 구조의 종이 톤으로 뒤집힙니다.
- 1600px 데스크톱 3열 벤치, 1180px 이하 1열 스택, 390px 모바일까지 가로 스크롤 없이 대응합니다.

## 브라우저 지원

- `linear()`는 Chrome 113+, Safari 17.2+, Firefox 112+에서 동작합니다.
- 그보다 오래된 브라우저를 위해 CSS 탭 주석에 `cubic-bezier` 대체값을 함께 적어 두면 됩니다. KEYFRAMES 탭은 어디서나 동작합니다.
- 설정은 `localStorage`(`motion-spring-lab-v1`)에 저장되어 새로고침해도 유지됩니다.

## 알려진 한계

- CSS `linear()`는 미리 계산된 곡선이라, 중간에 애니메이션을 끊으면 속도를 이어받지 못합니다. 그런 인터랙션은 JavaScript 스프링이 필요합니다.
- 스프링 내보내기는 40개 스톱 근사입니다. 아주 낮은 감쇠에서 긴 꼬리는 살짝 뭉개질 수 있습니다.
- `window.__lab.seek(0.35)` 같은 디버그 핸들이 열려 있습니다. 특정 프레임을 링크로 공유할 때 쓸 수 있습니다.
