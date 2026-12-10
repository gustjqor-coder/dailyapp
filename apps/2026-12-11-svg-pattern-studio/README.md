# SVG Pattern Studio — seamless tile craft

웹·앱 배경, 히어로 배너, 카드 서피스, 패키지 브랜딩에 바로 쓸 수 있는 **심리스 SVG 벡터 패턴 스튜디오**.
패턴 10종을 타일 단위로 조절하고, 실제 UI 목업 위에 적용해 본 뒤, 한 줄의 CSS나 SVG·PNG로 내보냅니다.

`index.html` 하나로 동작합니다 — 외부 CDN·폰트·이미지 요청 0, `file://`에서 바로 열립니다.

## 실행

```bash
cd dailyapp/apps/2026-12-11-svg-pattern-studio
open index.html            # 또는 python3 -m http.server 8000
```

## 패턴 10종

| # | 패턴 | 특징 |
| --- | --- | --- |
| 01 | Dot Matrix | 격자 도트, 스태거로 홀수 행을 밀어 하프드롭 배치 |
| 02 | Blueprint Grid | 얇은 보조선 + 타일 경계의 강조선 (블루프린트/그래프 페이퍼) |
| 03 | Crosshatch | ±45° 두 벌의 사선을 교차, 한 벌은 액센트 색 |
| 04 | Isometric | 2:1 등각 육면체(상판·좌면·우면 3면 음영) 타일링 |
| 05 | Diagonal | 45° 스트라이프, 액센트와 교대 |
| 06 | Organic Waves | 위상이 어긋난 사인 웨이브 행 |
| 07 | Checker | 2색 체커, 모서리 반경과 간격 조절 |
| 08 | Bauhaus Arcs | 쿼터 서클 두 색 교대 (바우하우스 아크) |
| 09 | Halftone | 위치에 따라 반지름이 변하는 하프톤 그라데이션, 두 색 보간 |
| 10 | Plus Lattice | 격자 위 플러스 도형, 두 색 교대 |

## 컨트롤

- **Tile size** 24–140px · **Weight**(선 두께/도트 반지름) · **Density**(타일 안 셀 수 2–10) · **Stagger**(홀수 행 오프셋) · **Rotation** 0–360° · **Opacity**
- **Color** Background / Ink / Accent 3색 — 네이티브 컬러 피커 + HEX 입력(유효성 검사)
- **Rotation은 심리스**입니다. 임의 각도에서 사각 타일이 이어지지 않는 문제를 피하려고, 회전각을 유리 근사(분모 ≤10)로 스냅한 뒤 그 **초격자(supercell)** 크기를 계산해 SVG 타일 크기로 씁니다. 그래서 내보낸 CSS는 어떤 각도에서도 이음매가 없습니다.

## 프리뷰 2가지

1. **Tile** — 타일이 반복되는 캔버스. 50–240% 줌, 타일 경계 가이드 토글, 실제 타일 크기·셀 수 배지
2. **Mockup** — 같은 패턴을 히어로 배너 · 내비 · 프라이싱 카드 · 프로덕트 카드 · 버튼 위에 적용한 라이브 UI 목업 (스테이지 폭에 따라 1–2열로 반응)

## 프리셋 & 라이브러리

- 큐레이션 프리셋 6종 — **Swiss Technical · Bauhaus Warm Dots · Blueprint Iso · Editorial Halftone · Neon Matrix · Deco Ribbon**
- **My library** — 현재 상태를 이름 붙여 저장, 클릭으로 불러오기, 삭제 (localStorage, 최대 24개)
- **Shuffle**(`R`) — 패턴·타일 크기·밀도·가중치·회전·팔레트를 한 번에 변주
- 다크 / 라이트 스튜디오 테마(`D`), 상태·테마·라이브러리는 새로고침 후에도 복원

## 내보내기

| 출력 | 형식 |
| --- | --- |
| Copy CSS | `background-color` + `background-image: url("data:image/svg+xml,…")` + `background-size` (초격자 크기) |
| Copy SVG | `<pattern>` 정의가 들어간 독립 SVG 마크업 |
| .SVG | 같은 SVG 파일 다운로드 |
| PNG / PNG 2× | 오프스크린 Canvas로 래스터화 (2×는 고해상도, 최대 4096px) |

## 단축키

`R` 셔플 · `1`/`2` 타일/목업 · `D` 테마 · `G` 가이드 · `Ctrl/⌘ + C` CSS 복사

## 검증

Playwright Chromium, `file://` 기준.

- 1600×1028 / 1024×900 / 390×844 — 가로 오버플로 0, 잘림 없음
- 콘솔·페이지 에러 0, 외부 네트워크 요청 0 (Inter · JetBrains Mono는 base64 임베드)
- 34개 자동 체크: 패턴 10종 전환, 슬라이더·HEX·가이드·줌, 프리셋 적용, 목업 뷰, 저장/새로고침 복원/삭제, CSS·SVG 복사, SVG·PNG·PNG 2× 다운로드, 단축키, 테마
- 회전 30°에서 내보낸 타일의 좌/우·상/하 가장자리 픽셀 차이 < 3/255 — 이음매 없음 확인
