# Pricing Table & Toggle Studio

SaaS 요금제 테이블과 **월/연간 결제 토글**을 실제로 조작해 보면서 만들고, **CSS · Tailwind · React TSX**로 내보내는 Pricing Table & Toggle 스튜디오입니다.
외부 라이브러리·CDN·네트워크 요청이 전혀 없고, `index.html` 하나를 더블클릭해 `file://`로 열어도 그대로 동작합니다(Inter · JetBrains Mono 서브셋 인라인 내장).

## 핵심 기능

- **시나리오 프리셋 6종** (`1`–`6` 키)
  1. **SaaS Starter** — Free / Pro / Team (4-tier 확장 시 Enterprise) · USD
  2. **AI Credits** — Hobby / Builder / Scale (+ Enterprise) — 월 크레딧 모델
  3. **Design System** — Solo / Studio / Enterprise (+ Agency) — 에디터 단위 라이선스
  4. **Developer API** — Free / Growth / **Custom**(가격 대신 "Custom" 라벨) (+ Enterprise "Let's talk")
  5. **Membership** — Basic / Plus **2-tier** (+ Family / Enterprise) — 2열 그리드
  6. **Korean Local** — 무료 / 프로 / 비즈니스 (+ 엔터프라이즈) — 기본 통화 **KRW**, 한국어 문구
- **실제로 동작하는 인터랙티브 스테이지** — 브라우저 목업 없이 스테이지 자체가 요금제 페이지입니다(헤더 → 월/연간 토글 → 카드 그리드 → 비교 매트릭스 → 보증 문구).
  - **월/연간 결제 토글** — 슬라이딩 노브 토글, **"Save 20%" 할인 알약**(팝 애니메이션), 전환 시 가격 **롤 애니메이션**(`pr-roll`, blur + translateY)이 카드의 통화·가격·`/mo`에 적용됩니다. 스테이지 토글과 좌측 레일 세그먼트는 양방향 동기화
  - **통화 전환** — USD($) · KRW(₩) · EUR(€). `$29 → ₩40,020 → €27`처럼 환산 후 통화별 반올림(KRW 1만 원 이상 1,000원·그 외 100원 단위, USD/EUR 정수)과 천 단위 콤마, 연간 총액(`billed annually ($278/yr)` · `연 결제 (₩278,000/년)`)까지 자동 계산. 무료 플랜은 `per seat · free forever`
  - **연간 할인율 슬라이더**(0–40%, 5% 단위) — 0%면 할인 알약이 사라지고, 가격·연 총액이 즉시 다시 계산
  - **CTA 클릭 피드백** — 카드의 CTA 버튼을 누르면 하단 피드 바가 뜨거워지며 `CTA → Pro · "Start 14-day trial" · $23/mo · billed annually`처럼 표시
  - **Replay roll** — 가격 롤 애니메이션을 다시 재생, **Matrix** — 비교 매트릭스 아래쪽을 여닫음
- **커스터마이징**
  - **룩 6종** — Vercel Crisp · Linear Midnight · Stripe Clean · Soft Tint · Neo-Brutal · Editorial Paper. 카드마다 실제 토큰으로 그린 미니 가격표 프리뷰가 있고, 배경·표면·테두리·그림자·타이틀 서체(Editorial은 세리프)·특징 카드 스타일(Soft Tint 그라데이션 틴트, Neo-Brutal 하드 섀도 + 강조색 채움, Editorial 검정 반전)·아이브로우 스타일이 스테이지와 3종 내보내기에 즉시 반영됩니다
  - **레이아웃** — Standard(카드 정렬) ↔ **Featured lift**(추천 카드 `scale(1.045)` + 글로우/링/그림자), **2 / 3 / 4 tiers**, **비교 매트릭스 토글**(카드 아래 기능 비교 표 — 그룹 헤더 · 추천 열 강조 · `✓`/`—`/값)
  - **형태 & 강조색** — Card Radius(6–28px), Density(Compact / Default / Airy — 카드 패딩·간격·타이틀/가격 크기), **강조색 스와치 9종 + HEX 직접 입력 + 컬러 피커**(명도에 따라 글자색 `accent-ink`를 검정/흰색으로 자동 대비)
  - **표시 토글 4종** — Show savings badge · Show "Popular" ribbon · Show seat / unit subtext · Show guarantee footnote
- **플랜 편집**
  - 상단 티어 탭(Free / Pro / Team …)으로 편집할 플랜 선택 — 추천 플랜 탭에는 점 표시
  - **플랜 이름 · 배지 문구 · 월 가격 · CTA 라벨 · 설명**을 실시간 편집(현재 통화 기준으로 입력하면 USD 기준가로 환산 저장), **Highlight this plan** 토글로 추천 카드 전환(한 장만 강조)
  - Custom 티어(Developer API)는 가격 입력이 비활성화되고 "Custom" 라벨을 표시
- **단일 출처 내보내기 3탭** — 스테이지 라이브 CSS와 CSS·React 내보내기가 모두 `buildPricingCSS(S)` 하나에서 나옵니다.
  - **CSS** — `:root` 토큰(`--pr-accent*`, `--pr-canvas/surface/ink/line`, `--pr-radius`, `--pr-pad-*`, `--pr-gap`, `--pr-feat-*`, `--pr-shadow*`, `--pr-cols` …) · `.pr-page`/`.pr-wrap`/`.pr-head`/`.pr-eyebrow`/`.pr-title`/`.pr-billing`/`.pr-toggle`/`.pr-toggle-knob`/`.pr-save` · `.pr-grid`(count·layout) · `.pr-card`/`.pr-featured` · `.pr-badge`/`.pr-plan`/`.pr-desc`/`.pr-price-row`/`.pr-price`/`.pr-unit`/`.pr-cta`/`.pr-feats`/`.pr-check` · `.pr-matrix`/`.pr-mx-*` · `.pr-guarantee` · `@keyframes pr-roll`/`pr-pop` · `prefers-reduced-motion` · 900px/620px 반응형
  - **Tailwind** — `tailwind.config.js` `theme.extend`(pr 색 토큰·`borderRadius.pr`·`boxShadow.pr`/`pr-feat`·`fontFamily.pr`/`prHead`·`pr-roll`/`pr-pop` 키프레임·애니메이션) + 임의값 유틸리티로 만든 `PricingTable.tsx` (월/연간 `useState` 토글 포함)
  - **React TSX** — `PRICING_CSS`(CSS 탭과 바이트 단위 동일) · `CONFIG` · `TIERS` · `MATRIX` · `roundMoney`/`priceFor`/`annualTotalFor`/`bulletsFor` · `<PricingTable />` 컴포넌트(토글 상태 포함)
  - 원클릭 복사 + `.css` / `.tailwind.tsx` / `.tsx` 다운로드, 플랜 이름·설명의 따옴표도 안전하게 이스케이프
- **내 프리셋** — 이름을 붙여 최대 12개 저장·적용·삭제(`localStorage`). 스튜디오 상태(모든 컨트롤·편집한 플랜)와 테마는 새로고침 후 복원되며, 손상된 저장값은 범위로 클램프됩니다.
- **스튜디오 UI** — 라이트/다크 테마(`data-theme`를 `<html>`에도 적용), 1600×1028 3열(300 / 가변 / 344)에서 좌우 레일 내부 스크롤 없음 + 기본 상태에서 스테이지 스크롤 없이 전체 표시, ≤1180px 세로 흐름(스테이지 상단 + 레일 2열), ≤760px 1열. 가로 오버플로 0.

## 단축키

| 키 | 동작 |
| --- | --- |
| `1`–`6` | 시나리오 프리셋 적용 |
| `B` | 월/연간 결제 전환(가격 롤) |
| `T` | 라이트 / 다크 테마 |
| `C` | 현재 코드 탭 복사 |

> 입력 필드에 포커스가 있을 때는 `1–6`·`B`·`T`·`C` 단축키가 입력을 방해하지 않습니다.

## 실행

```bash
cd dailyapp/apps/2026-12-23-pricing-table-studio
open index.html          # 또는 python3 -m http.server 8000
```

빌드 과정이 없습니다. 인터넷에 연결되지 않은 상태에서도 동작합니다.

## 검증

Playwright Chromium으로 1600×1028 · 1024×900 · 390×844에서 확인했습니다.

- 가로 오버플로 0 (1600→360 폭 스윕 19단계, 4 tiers + 매트릭스 상태 포함), 콘솔·페이지 에러 0, **외부 요청 0**(`file://` 동작), 내장 폰트 활성, 1600×1028에서 좌우 레일 내부 스크롤 0 · 스테이지 스크롤 0
- **106개 자동 체크 전부 통과** — 기본 상태(3-tier SaaS Starter · Stripe Clean · Annual −20% · $23/mo · $278/yr), 시나리오 6종(이름·통화·티어 수·추천 티어·가격·한국어 문구·Custom 티어), 룩 6종(캔버스·특징 카드 배경·강조색 잉크 대비·Neo-Brutal 2px 테두리·Editorial 세리프/다크 카드·Soft Tint 그라데이션), 스테이지/레일/키보드 `B` 월↔연간 토글과 롤 클래스·노브 이동, 할인율 0/30%와 알약 표시, 통화 USD/KRW/EUR 환산·반올림·총액, 티어 탭·이름/배지/CTA/설명/가격 편집·추천 하이라이트(단일 선택·해제)·2/4 tiers, Standard↔Featured lift(`matrix(1.045)`), 매트릭스 토글·버튼, 반경·밀도·강조색 스와치/HEX/컬러피커(잘못된 HEX 무시), 표시 토글 4종, 테마+영속, 입력 중 단축키 차단, `C` 클립보드 복사, CSS·Tailwind·React 탭 전환·`PRICING_CSS === CSS 탭`·CSS 백틱/`${` 없음·괄호 균형·편집값 반영·복사/3종 다운로드 파일 일치·상태 변경 시 코드 갱신, 프리셋 저장/적용/새로고침 복원/삭제·손상 JSON 클램프, CTA 피드백·롤 재생·`prefers-reduced-motion`, 반응형 1024/390(1열 그리드)
