# Shadow & Elevation Studio

광원 하나에서 **6단 CSS `box-shadow` 스택**을 만들고, 실제 UI 컴포넌트 위에서 입체감을 확인한 뒤 CSS · Tailwind · 디자인 토큰으로 바로 내보내는 단일 파일 그림자 스튜디오입니다. 2026-12-08(Day 06) Daily App.

![Shadow & Elevation Studio](preview.png)

## 이 앱으로 하는 일

- **광원 다이얼** — 각도 0–360°를 드래그(또는 방향키)로 돌리고, 높이(Elevation 0–100dp) · 부드러움(0–100%) · 주변광/직사광 비율(0–100%)을 조절합니다. 다이얼 안에서 빛은 노란 점, 그림자는 반대편 화살표로 표시됩니다.
- **6단 레이어 스택** — 광원에서 접촉(contact) → 키(key) → 주변광(ambient) 순서로 오프셋·블러·스프레드·불투명도가 자연스럽게 감쇠하는 스택을 자동 생성합니다. 레이어별로 켜고 끄기, X · Y · blur · spread · opacity · color 미세 조정이 가능하고, 한 번이라도 직접 만지면 **Manual**로 전환되어 광원과 분리됩니다(Re-sync로 다시 연결).
- **실제 UI 프리뷰** — Card · Floating Toolbar · Modal Dialog · Tactile Button · Input Field 5종을 Light / Dark 서피스에서 확인합니다. 서피스 틴트 색과 강도(0–30%), 상단 1px 엣지 라이트까지 조절할 수 있습니다.
- **프리셋 11종 + 내 프리셋** — Soft SaaS · Tactile pill · Material 3 L1–L5 · Neo-brutal · Glass float · Studio key · Paper note. 현재 상태를 이름 붙여 저장하고(최대 24개), 썸네일에서 바로 불러오거나 삭제할 수 있습니다.
- **원클릭 내보내기** — `box-shadow` CSS, `--shadow-sm`~`--shadow-2xl` 5단계 커스텀 프로퍼티, Tailwind v3 arbitrary value + v4 `@theme`, 디자인 토큰 JSON. 복사 또는 파일 다운로드.

## 빠르게 열기

빌드도, 서버도, 외부 요청도 필요 없습니다.

```bash
cd dailyapp/apps/2026-12-08-shadow-elevation-lab
open index.html            # macOS
# 또는
python3 -m http.server 8000 && open http://localhost:8000
```

## 화면 구성

| 영역 | 내용 |
| --- | --- |
| 01 Light Source | 광원 다이얼, 각도, Elevation · Softness · Ambient/Key |
| 02 Shadow Tint | 모든 레이어의 그림자 색(HEX · 프리셋 칩) |
| 중앙 스테이지 | 컴포넌트 5종 프리뷰, Light/Dark 서피스, Grid, 실시간 `box-shadow` 문자열, 5단계 elevation 스케일 |
| 03 Shadow Stack | 레이어 목록 · 토글 · 개별 편집 · 추가/삭제 · Re-sync |
| 04 Surface | 서피스 테마, 틴트 색/강도, Edge light |
| 05 Export | CSS · Variables · Tailwind · Tokens 복사, 코드 드로어 |

## 단축키

| 키 | 동작 |
| --- | --- |
| `T` | 스튜디오 라이트/다크 테마 |
| `G` | 캔버스 그리드 표시 |
| `1`–`5` | Card · Toolbar · Modal · Button · Input |
| `E` | 코드 내보내기 드로어 |
| `←` `→` (다이얼 포커스) | 광원 2° (Shift로 10°) |

## 내보내기 예시

```css
/* Shadow & Elevation Studio — Day 06
   light 18° · 30dp · soft 70 · ambient 62%
   5 layers · 5 on */

.elevation {
  box-shadow:
    -0.2px 0.6px 2.5px 0px rgba(16, 26, 46, 0.074),
    -0.8px 2.4px 8.6px -0.4px rgba(20, 31, 51, 0.112),
    -2.9px 9px 26.7px -1.9px rgba(25, 36, 57, 0.118),
    -6.8px 21px 56.9px -4.8px rgba(29, 40, 62, 0.101),
    -12.7px 39px 99.2px -9.3px rgba(34, 45, 67, 0.074);
}
```

`Variables` 탭은 같은 광원에서 `sm · md · lg · xl · 2xl` 다섯 단계를 뽑아 `:root`에 넣어 줍니다. Tailwind 탭은 v3용 arbitrary value와 v4용 `@theme` 블록을 함께 제공합니다.

## 그림자는 어떻게 만들어지나

`genStack(light, n, tint, scale, surface)` 한 함수가 전부입니다.

1. 높이를 픽셀 반경 `R = 8 + H × 2.4`로 바꾸고(H = elevation/100 × 44),
2. 레이어 깊이 `t`(0→1)에 따라 **오프셋은 t^2.2**, **블러는 t^2**로 커지며,
3. 불투명도는 가운데 레이어가 가장 진한 종 모양(`0.62 + 0.38·sin(π·t^0.8)`)으로 분배되고,
4. 오프셋 방향은 광원 각도의 반대(`-sin θ, cos θ`),
5. 다크 서피스에서는 전체 알파를 0.7배로 낮춰 검은 덩어리가 되지 않게 합니다.

각 레이어는 `rgba()` 문자열로 합쳐져 `box-shadow` 한 줄이 되고, `--pv-shadow` 커스텀 프로퍼티를 통해 프리뷰의 모든 서피스에 즉시 적용됩니다. 코드를 열어 `genStack`의 상수만 바꿔도 스튜디오 전체(프리셋 썸네일·토큰·내보내기)가 같은 수식을 따릅니다.

## 저장되는 것

| 키 | 내용 |
| --- | --- |
| `ses.v1.state` | 광원, 레이어, 서피스, 컴포넌트, 스튜디오 테마 |
| `ses.v1.presets` | 직접 저장한 프리셋 스냅샷(최대 24개) |
| `ses.v1.theme` | 마지막 스튜디오 테마 |

`Reset`은 프리셋을 지우지 않고 현재 상태만 Soft SaaS 기본값으로 되돌립니다.

## 파일

```
2026-12-08-shadow-elevation-lab/
├── index.html   # 앱 본체 — HTML + CSS + JS, 폰트까지 인라인 (외부 요청 0)
├── preview.png  # 1600×1028 @2x 스크린샷
├── README.md
└── CLAUDE.md    # 이어서 확장할 때의 구조·수식·아이디어
```

## 검증

Playwright(Chromium)로 1600×1028 · 1024×900 · 390×844에서 확인했습니다.

- 가로 오버플로 0, 콘솔/페이지 에러 0, 외부 네트워크 요청 0
- 광원 다이얼 드래그·키보드, 레이어 토글/편집/추가/삭제/Re-sync
- 컴포넌트 5종 전환, Light/Dark 서피스 + 스튜디오 테마 전환
- 프리셋 적용·저장·불러오기·삭제, `localStorage` 복원
- CSS/변수/Tailwind/JSON 복사, 코드 드로어 탭·Escape 닫기, 파일 다운로드

## 브라우저

Chrome 111+ · Edge 111+ · Safari 16.4+ · Firefox 113+ (`color-mix()` 기준). `dialog` · `backdrop-filter`가 없어도 레이아웃과 기능은 그대로 동작합니다.
