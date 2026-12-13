# Icon & Favicon Kit Studio — app icon & favicon craft

앱 아이콘 한 개를 **512² 마스터에서 정밀하게 조율하고, 실제로 쓰이는 모든 표면에서 확인한 뒤, 파비콘 키트로 그대로 내보내는 스튜디오**입니다.
배경 4종 · 심볼 22종/모노그램/커스텀 SVG 위에 크기·오프셋·회전·곡률(Apple 스쿼클 근사)·내측 베벨·광택·그레인을 얹고,
iOS 홈 화면 · Android 마스크 · 브라우저 탭 · macOS 독 · Windows 작업 표시줄 · 채팅 아바타 · 북마크 바에서 동시에 확인합니다.
마음에 드는 아이콘은 `<head>` 태그 8줄 · `site.webmanifest` · `favicon.svg`로 복사하고, PNG 16/32/180/512로 내려받습니다.

`index.html` 하나로 동작합니다 — 외부 CDN·폰트·이미지 요청 0, `file://`에서 바로 열립니다.

## 실행

```bash
cd dailyapp/apps/2026-12-14-icon-favicon-studio
open index.html            # 또는 python3 -m http.server 8000
```

## 아이콘 컴포저

| 영역 | 내용 |
| --- | --- |
| **배경** | Solid · Linear Gradient(각도 0–360°) · Radial Gradient · Glassy Glow(하이라이트 + 액센트 글로우) |
| **전경** | 내장 SVG 심볼 22종 · 모노그램 1–2글자(웨이트 100–900 · 자간 · 크기) · 커스텀 SVG 붙여넣기 |
| **정밀 컨트롤** | 전경 크기 40–90%(세이프존) · X/Y 오프셋 ±12% · 회전 ±180° · 코너 곡률 0–50% · Apple 스쿼클 토글 |
| **표면 마감** | 내측 베벨 링(위 하이라이트 · 아래 그림자) · 광택 시엔 · 미세 그레인(feTurbulence) · 심볼 소프트 섀도 |
| **잉크** | Auto(배경 휘도로 판정) · White · Ink 3모드 |

심볼 22종: Bolt · Star · Spark · Code · Cube · Camera · Compass · Leaf · Rocket · Heart · Layers · Flame · Gem · Aim · Pulse · Terminal · Grid · Shield · Arrow · Moon · Prism · Chat

## 프리셋 8종

| 프리셋 | 구성 | 참고 |
| --- | --- | --- |
| **Raycast Flame** | 주황→크림슨 선형 · 번개 | 기본값, 흰 잉크 |
| **Linear Slate** | 차콜 선형 · 레이어 | 다크 UI 계열 |
| **Notion Ink** | 잉크 솔리드 · 모노그램 N | 모노그램 예시, 곡률 15% |
| **Vercel Mono** | 블랙 솔리드 · 프리즘 | 미니멀 모노 |
| **Arc Sunset** | 라디얼 살구→바이올렛 · 로켓 | 라디얼 예시 |
| **Emerald Utility** | 그린 선형 · 큐브 | 유틸리티 계열 |
| **Nordic Frost** | Glassy Glow · 컴퍼스 | 글래스 배경 예시 |
| **Midnight Violet** | 라디얼 바이올렛 · 스파크 | 야간 모드 |

## 표면 프리뷰 (한 화면에서 동시에)

- **iOS 홈** — 스쿼클 아이콘 + 앱 이름 라벨, `GRID` 토글로 16/32px 세이프존(80% 원 + 크로스헤어) 오버레이
- **Android** — 적응형 원형 마스크와 스쿼클 마스크를 나란히, 점선 세이프 링 포함
- **브라우저 탭** — 라이트 탭바 · 다크 탭바(16px 파비콘)와 32px 확대 컷
- **macOS 독** — 프로스트 독 안의 44pt 아이콘(실행 점 포함)
- **Windows 작업 표시줄** — 24px 고정(pinned) 아이콘
- **채팅 아바타** — 64px 원형 마스크
- **북마크 바** — 16px 파비콘과 라벨

모든 슬롯은 같은 SVG 생성 함수로 그려지므로, 슬라이더를 움직이면 전 표면이 즉시 따라옵니다.

## 내보내기

| 탭 | 결과 |
| --- | --- |
| **HTML** | `icon`(svg/png 32/16) · `apple-touch-icon` · `manifest` · `theme-color` · `application-name` 메타 8줄 |
| **Manifest** | `site.webmanifest` JSON — name/short_name/start_url/display/theme_color/icons(512·180·32) |
| **SVG** | 독립 실행되는 `favicon.svg` 소스(외부 참조 0) |

- 원클릭 **복사**(Clipboard API → `execCommand` 폴백) + 토스트 확인
- **다운로드**: `favicon.svg` · `icon-16.png` · `icon-32.png` · `icon-180.png` · `icon-512.png`
- PNG는 SVG를 1024로 래스터한 뒤 고품질 다운샘플 — 모노그램일 때만 Inter 서브셋(약 22KB)을 SVG 안에 넣어 화면과 픽셀이 일치합니다
- **내 프리셋**: 이름 붙여 저장/적용/삭제(localStorage, 최대 24개), 새로고침 후에도 유지
- **가독성 패널**: 잉크 대 두 스톱의 WCAG 대비와 `3:1 graphic` / `AA text` 배지, 16/24/32/48px 실물 크기 스트립
- **라이트/다크 툴 테마** — 아이콘과 무관하게 UI만 전환, `localStorage`에 기억

## 단축키

`T` 테마 · `G` 세이프존 가이드 · `S` 프리셋 저장 · `C` 현재 탭 코드 복사

## 반응형

1600px 3열(컨트롤 296 / 스테이지 / 내보내기 348) → 1560px 이하 2열(스테이지 아래로 내보내기) →
1180px 이하 스테이지 세로 스택 → 1024px 이하 1열(스테이지 → 컨트롤 → 내보내기) → 390px 모바일.
모든 폭에서 가로 오버플로 0.

## 파일

```
2026-12-14-icon-favicon-studio/
├── index.html   # 앱 전체 (HTML + CSS + JS + base64 폰트) ~225KB
├── README.md    # 이 문서
├── CLAUDE.md    # 구조·함수·확장 아이디어
└── preview.png  # 대표 스크린샷 (3200×2056, DPR 2)
```
