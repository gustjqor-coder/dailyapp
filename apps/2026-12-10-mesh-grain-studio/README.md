# Mesh & Grain Backdrop Studio

**다중 라디얼 메쉬 그라데이션 + 필름 그레인**으로 히어로 섹션·카드·목업 배경을 만들고
`CSS` · `SVG` · `JSON` · `PNG` 네 가지로 바로 내보내는 단일 파일 디자인 스튜디오입니다.

빌드 없음, 외부 CDN 없음, 네트워크 요청 0건 — `index.html` 하나만 열면 `file://`에서도 그대로 동작합니다.

```
dailyapp/apps/2026-12-10-mesh-grain-studio/
├── index.html    ← 앱 전체 (HTML + CSS + JS + base64 폰트)
├── README.md
├── CLAUDE.md
└── preview.png
```

## 실행

```bash
git clone https://github.com/gustjqor-coder/dailyapp.git
cd dailyapp/apps/2026-12-10-mesh-grain-studio
open index.html          # macOS · 또는 파일을 브라우저로 드래그
# 로컬 서버로 열고 싶다면
python3 -m http.server 8000   # http://localhost:8000
```

## 무엇을 하는 앱인가

### 1. 인터랙티브 메쉬 캔버스
- **4–6개 컬러 노드**를 캔버스 위에서 직접 드래그하거나, 왼쪽 패널의 `X · Y · 크기 · 불투명도` 슬라이더로 조정
- 각 노드는 색상 피커와 `#RRGGBB` HEX 입력을 함께 지원 (잘못된 HEX는 원래 값으로 되돌림)
- **베이스 배경색** + **블렌드 모드 4종** — Normal / Screen / Multiply / Soft Light
  (Screen은 어두운 베이스에서 빛이 번지는 느낌, Multiply는 종이 위 잉크 느낌)
- 노드 추가·삭제(최소 4 / 최대 6), 선택한 노드만 슬라이더가 펼쳐지는 아코디언 UI
- 캔버스 비율 4종: **16:9 Hero · 1:1 Square · 9:16 Mobile · 4:3 Card**
- 핸들 표시 토글 — 완성된 그림만 보고 싶을 때 숨기면 됩니다

### 2. 필름 그레인 레이어
- SVG `feTurbulence` 기반 노이즈를 `overlay` 블렌드로 얹어 실제 필름·종이 질감을 냅니다
- **강도 0–100%**, **입자 크기 Fine / Medium / Coarse**, **흑백 / 컬러 그레인**
- 시드(seed)를 바꾸면 같은 설정에서도 그레인 결이 달라집니다 — `그레인 시드` 버튼 또는 셔플

### 3. 마무리
- 전체 **가우시안 블러**(0–120px)로 노드 경계를 뭉개고
- **비네트**(0–100%)로 네 귀퉁이를 눌러 시선을 중앙에 모읍니다

### 4. 셔플 (Shuffle)
- 버튼 한 번 또는 `R` 키로 **팔레트·좌표·그레인 시드**를 한꺼번에 변주
- HSL 조화(analogous / split / triad / mono / duo) 중 하나를 골라 어두운/밝은 베이스에 맞춰 색을 배치하므로,
  무작위로 눌러도 색이 깨지지 않습니다

### 5. 큐레이션 프리셋 5종 + 내 프리셋
| 프리셋 | 분위기 |
| --- | --- |
| **Nordic Dawn** | 차가운 새벽 블루 + 웜 하이라이트 |
| **Obsidian Copper** | 흑요석 위 구리 광택, 진한 비네트 |
| **Matcha Mist** | 라이트 베이스 · 녹차 안개 (Multiply) |
| **Electric Cobalt** | 새추럴 블루 · 네온 핑크 |
| **Warm Paper Grain** | 아이보리 종이 + 거친 필름 그레인 |

- 지금 상태를 이름 붙여 저장 → `localStorage`에 보관, 새로고침해도 유지
- 저장한 프리셋은 클릭으로 적용, `×`로 삭제

### 6. 내보내기 4종
| 탭 | 내용 | 쓰는 곳 |
| --- | --- | --- |
| **CSS** | 다중 `radial-gradient` + `background-blend-mode` + 그레인 `::after`(SVG data-URI) | 웹 히어로·카드 배경 |
| **SVG** | `radialGradient` + `feTurbulence` 필터 + `mix-blend-mode`가 담긴 독립 벡터 | 일러스트·목업·`<img>` |
| **JSON** | 노드 좌표·픽셀 반경·그레인 시드·마무리 값 | 다른 도구·코드에서 재생성 |
| **PNG** | 오프스크린 `<canvas>` 렌더링, 1× / 2× (최대 3200×1800) | Figma·PPT·썸네일 |

- 코드 탭은 **원클릭 복사**(토스트 피드백, `file://`에서는 `execCommand` 폴백)
- PNG는 CSS와 같은 비율·같은 시드로 다시 그리므로 미리보기와 결과가 일치합니다

### 7. 스튜디오 UX
- 다크 / 라이트 스튜디오 테마 (`D`)
- 단축키: `R` 셔플 · `D` 테마 · `H` 핸들 · `1–6` 노드 선택, 선택한 핸들은 방향키로 1px(Shift 5px) 이동
- 모든 상태(노드·블렌드·그레인·비율·테마·탭)를 `localStorage`에 자동 저장
- 1600px 3열 → 1024px 스테이지 상단 + 컨트롤/프리셋 2단 → 390px 1열까지 가로 스크롤 없이 대응

## 설계 메모

- **폰트**: Inter · JetBrains Mono를 base64로 인라인 — 외부 요청 없이 어디서나 같은 서체
- **블렌드 구현**: 라이브 미리보기는 노드별 `mix-blend-mode`, 내보내기는 CSS `background-blend-mode`, PNG는 Canvas2D `globalCompositeOperation`, SVG는 `style="mix-blend-mode"` — 네 경로가 같은 결과를 냅니다
- **블러 순서**: 메쉬 → 블러 → 그레인 → 비네트. 그레인을 블러 뒤에 얹어야 입자가 뭉개지지 않습니다
- **좌표계**: 노드 X/Y는 %(0–100), 크기는 캔버스 짧은 변 대비 % → 비율을 바꿔도 구도가 유지됩니다
- **내보내기 기준 해상도**: 16:9=1600×900, 1:1=1080×1080, 9:16=1080×1920, 4:3=1440×1080 (PNG 2×는 두 배)

## 검증

Playwright(Chromium)로 64개 자동 체크를 통과했습니다.

- 1600×1028 / 1024×900 / 390×844에서 가로 오버플로 0, 콘솔·페이지 에러 0, 외부 네트워크 요청 0
- 핸들 드래그, 프리셋 5종, 그레인 강도·입자·모노, 블렌드 4종, 셔플, 노드 추가/삭제/최대 6개 제한
- 비율 4종 캔버스 실제 크기 변화, HEX 유효성, CSS/SVG/JSON 탭 내용, 클립보드 복사, PNG 1600×900 · 3200×1800 생성
- 커스텀 프리셋 저장/적용/삭제, 새로고침 후 상태·테마·프리셋 복원, 단축키 `H`·`R`
