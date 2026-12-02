# Swatch & Contrast Lab

팔레트를 고르면 **실제 UI에 어떻게 보이는지**와 **WCAG 명도대비를 통과하는지**를 동시에 확인하는 디자인 스튜디오입니다.
빌드 도구 없이 `index.html` 하나로 바로 열립니다.

![Swatch & Contrast Lab 미리보기](preview.png)

## 핵심 기능

- **4개 디자인 토큰** — Background · Surface · Primary accent · Text. 네이티브 컬러 피커와 Hex 직접 입력을 모두 지원합니다.
- **큐레이션 프리셋 6종** — Linear Slate, Warm Editorial, Mint SaaS, Swiss Paper, Nocturne Violet, Blue Hour. 카드를 누르면 팔레트 전체가 한 번에 전환됩니다.
- **실시간 WCAG 2.1 명도대비** — 본문 텍스트 4.5:1(AA)·7:1(AAA), UI 경계 3:1 기준으로 5개 조합을 즉시 계산하고 `AA`/`AAA`/`UI 3:1` 배지를 채웁니다.
- **라이브 UI 프리뷰** — 대시보드 목업(내비게이션, 메트릭 카드, 입력창, 배지, 알림 토스트)이 선택한 팔레트로 즉시 렌더링됩니다. Desktop / Mobile 폭 전환 지원.
- **원클릭 내보내기** — `:root { … }` CSS Variables와 Design Tokens JSON을 클립보드로 복사하고, 완료 토스트를 띄웁니다.
- **자동 파생 색** — Muted text는 AA(4.5:1)를 유지하는 선에서 가장 어두운 톤으로 계산되고, Accent 위 라벨 색은 흰색/검정 중 대비가 큰 쪽이 자동 선택됩니다.
- **상태 보존** — 팔레트가 URL 해시(`#08090a-16181a-5e6ad2-f7f8f8`)에 저장되어 새로고침하거나 링크로 공유해도 그대로 복원됩니다.

## 실행 방법

```bash
# 방법 1 — 그냥 열기
open index.html

# 방법 2 — 로컬 서버 (클립보드 API가 확실하게 동작)
python3 -m http.server 8000
# http://localhost:8000
```

외부 CDN, 폰트 요청, 빌드 단계가 없습니다. Inter 폰트는 OFL 라이선스로 파일 안에 임베드되어 오프라인에서도 동일하게 보입니다.

## 프리셋

| 프리셋 | Background | Surface | Accent | Text |
| --- | --- | --- | --- | --- |
| Linear Slate | `#08090A` | `#16181A` | `#5E6AD2` | `#F7F8F8` |
| Warm Editorial | `#F6F1E9` | `#FFFDF8` | `#C2410C` | `#1C1917` |
| Mint SaaS | `#EFF8F4` | `#FFFFFF` | `#0E9F6E` | `#0C2B23` |
| Swiss Paper | `#F4F4F1` | `#FFFFFF` | `#111111` | `#111111` |
| Nocturne Violet | `#0F0D17` | `#1A1526` | `#A78BFA` | `#F4F0FB` |
| Blue Hour | `#0A1420` | `#111F2E` | `#54B4FF` | `#E8F1FA` |

6종 모두 텍스트 조합 4개에서 WCAG AA를 통과합니다.

## 파일 구조

```
2026-12-03-swatch-contrast-lab/
├── index.html   # 앱 전체 (HTML + CSS + JS, 약 1,200줄)
├── preview.png  # 미리보기 스크린샷
├── README.md
└── CLAUDE.md    # Claude Code로 이어서 확장할 때의 안내
```

## 검증 기록

- Chromium 1600×1000 (DPR 2)에서 렌더링, 콘솔 에러 0건 · 페이지 에러 0건
- 6개 프리셋 전환·Hex 입력·복사·Desktop/Mobile 전환 동작 확인
- 프리뷰 내부 요소가 카드 경계를 넘는 오버플로 0건
