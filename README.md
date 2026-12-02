# Daily Apps

매일 아침 하나씩 추가되는 미니 웹앱 모음입니다.
모든 앱은 **빌드 없이 `index.html` 하나로** 바로 열리고, 외부 CDN이나 서버 없이 동작합니다.

## 앱 목록

| Day | 날짜 | 앱 | 한 줄 소개 |
| --- | --- | --- | --- |
| 01 | 2026-12-03 | **[Swatch & Contrast Lab](apps/2026-12-03-swatch-contrast-lab/)** | 팔레트 4색을 편집하면 WCAG 2.1 명도대비와 실제 UI 프리뷰가 실시간으로 따라오는 디자인 스튜디오 |

### Day 01 · Swatch & Contrast Lab

[![Swatch & Contrast Lab](apps/2026-12-03-swatch-contrast-lab/preview.png)](apps/2026-12-03-swatch-contrast-lab/)

- 4개 디자인 토큰(Background · Surface · Primary accent · Text) 컬러 피커 + Hex 입력
- 큐레이션 프리셋 6종 원클릭 전환 (Linear Slate, Warm Editorial, Mint SaaS, Swiss Paper, Nocturne Violet, Blue Hour)
- 실시간 WCAG 2.1 대비 계산과 AA / AAA / UI 3:1 배지
- 버튼 · 입력창 · 배지 · 메트릭 카드 · 알림 토스트가 들어간 라이브 UI 프리뷰 (Desktop / Mobile)
- CSS Variables / Design Tokens JSON 원클릭 복사 + 완료 토스트
- 팔레트 상태를 URL 해시에 저장해 새로고침·공유에도 유지

```bash
git clone https://github.com/gustjqor-coder/dailyapp.git
cd dailyapp/apps/2026-12-03-swatch-contrast-lab
open index.html          # 또는 python3 -m http.server 8000
```

## 폴더 규칙

```
apps/YYYY-MM-DD-{slug}/
├── index.html   # 앱 본체 (HTML + CSS + JS)
├── preview.png  # 미리보기 스크린샷
├── README.md    # 기능 요약과 실행 방법
└── CLAUDE.md    # Claude Code로 이어서 확장할 때의 구조 안내
```

각 앱의 `CLAUDE.md`에 파일 구조, 주요 함수, 다음 확장 아이디어가 정리되어 있어 언제든 이어서 키울 수 있습니다.
