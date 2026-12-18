# CLAUDE.md — OG & Social Preview Studio

Claude Code로 이어서 확장할 때의 구조 안내입니다. 빌드 도구는 없고 `index.html` 한 파일입니다.

## 파일 구조

```
index.html
├── <style>        디자인 토큰(:root / [data-theme="dark"]) · 3열 셸 · 좌측 컨트롤 · 중앙 캔버스/도크 · 우측 룩·프리셋·내보내기 · 소셜 카드 CSS · 반응형
├── <body>         상단바 / 좌: Template·Content·Brand Mark·Background·Accent&Type / 중앙: Stage(세이프존) + Dock(플랫폼 탭) / 우: Looks·My Presets·Export
└── <script>       한 개의 실행 블록 (아래 섹션 번호대로 이어짐)
    ├─ 1–2   basics · color · text measure / wrapLines / fitBlock
    ├─ 3     SYMBOLS · sanitizeCustom(DOMParser 허용목록) · markNode/avatarCircle
    ├─ 4     템플릿 5종: tplEditorial / tplHero / tplChangelog / tplQuote / tplMetric
    ├─ 5     buildOgSVG(state, opts) — 화면·미리보기·썸네일·SVG·PNG의 단일 출처
    ├─ 6     플랫폼 카드 빌더 pvX / pvKakao / pvSlack / pvLinkedIn / pvGoogle + PV 메타
    ├─ 7     buildMetaHtml / buildNextCode / joinUrl / imgUrl / att / jsq
    ├─ 8     DEF · LOOKS 8종 · cleanState · localStorage 키(SKEY/PKEY/TKEY)
    ├─ 9–12  render* · measureTrunc · fitCanvas · fitPanes · reflect · 프리셋 · 내보내기 · 테마
    └─ 13–14 wire() · window.__ogs 테스트 훅 · init()
```

## 파이프라인

```
state ──▶ buildOgSVG(state, {prefix, font?, crop?, record?}) ──▶ SVG 문자열
             ├─ 화면 캔버스        prefix:'cv', record:true   (#canvas innerHTML)
             ├─ 플랫폼 미리보기    prefix:'px'|'pk'|'ps'|'pl'|'gx'…, 카카오 썸네일은 crop:'square'
             ├─ 룩 썸네일          prefix:'th0'…'th7' (LOOKS[i].sample 문구 합성)
             ├─ SVG 복사/다운로드  prefix:'exp', font:true → 자립형 SVG
             └─ PNG 1×/2×          같은 'exp' SVG → Blob URL → Image → Canvas.toBlob
```

- `buildOgSVG()`는 `{template, bgType, bg1, bg2, accent, tex, texOp, angle, align, titleScale, showSafe 제외}`만 봅니다. 색에서 dark/ink/inkMuted/onAccent를 파생합니다(`relLum(bg1)` 기준, 그라데이션은 bg1 62% + bg2 38%).
- 모든 템플릿 함수는 `(st, ctx, p, o)` 시그니처. `p`는 SVG `<defs>` id 접두사 — **화면 밖 여러 썸네일이 한 DOM에 공존하므로 접두사가 겹치면 그라데이션이 섞입니다.**
- 텍스트 줄바꿈은 `<text>` 자동 줄바꿈이 없어 `fitBlock(text, maxW, baseSize, maxLines, weight, opts)`가 캔버스 `measureText`로 계산합니다(Inter 우선, 한글은 시스템 폰트 폴백). `opts.lsEm`은 자간을 em 비율로, 크기가 줄어도 비례합니다.
- `LAST_LAYOUT`은 `opts.record:true`일 때만(화면 캔버스 렌더) 기록합니다. 테스트 훅 `window.__ogs.layout()`으로 확인.
- `opts.crop:'square'`는 viewBox만 `285 0 630 630`으로 바꿉니다 → 세이프존 1:1 중앙 크롭과 동일한 영역(카카오 썸네일).

## 주요 함수 / 상수

| 함수 / 상수 | 역할 |
| --- | --- |
| `DEF` | 기본 상태 — hero + Midnight Grid, 샘플 문구·추가 필드 포함 |
| `LOOKS` | 룩 8종. `LOOK_KEYS` 10개 필드(`template, bgType, bg1, bg2, accent, tex, texOp, angle, align, titleScale`)만 적용되고 `sample`은 썸네일 전용 |
| `cleanState(raw)` | 타입·HEX·enum·범위 검증 후 병합. localStorage·프리셋·`__ogs.setState`의 관문 |
| `sanitizeCustom(input, prefix)` | DOMParser로 파싱 → 허용 태그/속성만 직렬화, `script`·`on*`·`href`·`style` 제거, id는 `${prefix}-cu#`로 개명. 실패 시 null → 이니셜 폴백 |
| `markNode / avatarCircle` | 마크 타일(이니셜·심볼·커스텀·없음), 작성자 아바타 원 |
| `wrapLines / fitBlock` | 측정·단어/글자 단위 줄바꿈·최대 줄 수까지 자동 축소·말줄임 |
| `T / drawLines / richRow` | SVG `<text>`·여러 줄·tspan 혼합 행 |
| `buildOgSVG` | **단일 출처.** `font:true`면 `<style><![CDATA[@font-face…]]></style>` 삽입 |
| `pvX … pvGoogle` | 플랫폼 카드 DOM. `[data-trunc="title|desc"]`는 `.trunc1/.trunc2`로 잘림 측정 대상 |
| `measureTrunc` | 숨겨진(visibility) 패널도 레이아웃이 잡혀 있으므로 `scrollHeight > clientHeight`로 5개 플랫폼을 동시에 측정 → `TRUNC`, 탭 점, `.pv-note`, `#warnStrip` |
| `fitCanvas / fitPanes` | 캔버스는 `stageBody` 치수에 맞춰 px 크기 계산(모바일 ≤760은 CSS `aspect-ratio`), 미리보기 카드는 `transform: scale()`로 패널에 맞춤(origin top center + marginTop 중앙 정렬) |
| `renderCanvas / renderPlatforms / renderCode / renderCounters` | render() 구성 요소. render() 끝에서 rAF로 `afterRender()`(측정·fit) |
| `reflect / fillInputs` | reflect는 세그·슬라이더·컬러·패널·세이프존·활성 룩 등 비텍스트 UI, fillInputs는 로드/프리셋 적용 때 텍스트 필드까지 채움 |
| `exportSvgString / svgToPngBlob / downloadPng` | 내보내기. PNG 파일명 `og-image-1200x630.png` / `og-image-2400x1260.png` |
| `buildMetaHtml / buildNextCode` | `att()`(HTML 속성), `jsq()`(JS 문자열)로 이스케이프. `og:image`는 `imgUrl()` = origin + `/og-image.png` |
| `window.__ogs` | 테스트 훅: `state, DEF, LOOKS, setState, svg(), exportSvg(), code(), layout(), trunc(), presets(), applyLook, applyPreset, sanitizeCustom, canvasSvg(), fitCanvas, fitPanes, render, saveNow` |

## 상태 모델

- 텍스트/선택/수치 필드는 `DEF`의 키와 1:1. `TEXT_FIELDS` 맵이 input id → state 키를 연결합니다.
- 저장: `localStorage['ogs.state.v1']`(120ms 디바운스 `saveSoon` + `pagehide`에서 `saveNow`), 프리셋 `ogs.presets.v1`(최대 12), 테마 `ogs.theme.v1`(`<head>`의 인라인 스크립트로 첫 페인트 전에 복원).
- `uiPlat`(활성 플랫폼 탭)과 `codeKind`('html'|'next')는 UI 전용이라 저장하지 않습니다.

## 주의

- **플랫폼 미리보기 측정**: 단일 패널은 `display:none`이 아니라 `visibility:hidden` + `position:absolute`입니다. `display:none`으로 바꾸면 레이아웃이 사라져 잘림 측정(`measureTrunc`)이 0이 됩니다. 그리드 패널은 `uiPlat==='grid'`일 때만 `renderGrid()`로 생성합니다.
- **잘림 판정**: `.trunc2`는 `-webkit-line-clamp:2` + `overflow:hidden`, Google 제목은 `nowrap + ellipsis` → 둘 다 `scrollHeight/clientHeight`, `scrollWidth/clientWidth`로 판정. CSS의 `line-clamp`·`font-size`·컨테이너 폭을 바꾸면 잘림 기준도 함께 바뀝니다.
- **카카오 말풍선**: `.k-bubble{flex:1; max-width:336px}` — 내용 폭에 따라 줄어들지 않게 `flex:1`이 필요합니다(없으면 텍스트 영역이 164px로 좁아져 기본 문구도 잘림).
- **캔버스 fit**: 1600px 3열에서 좌우 레일이 내부 스크롤 없이(974px) 들어가는지 확인하세요. 좌측 Content에 추가 필드를 늘리면 레일이 넘칩니다.
- **모바일**: ≤760px에서 캔버스는 `width/height` 인라인을 CSS `!important`로 덮고 `aspect-ratio:1200/630`을 씁니다(`fitCanvas()`가 ≤760에서 return). 도크는 406px 고정.
- **SVG id**: 모든 defs id는 `p`(prefix)로 시작합니다. 새 defs를 추가할 때 `${p}-`를 꼭 붙이세요.
- **내보내기 PNG**: `<img>`로 불러온 SVG는 외부 CSS가 없으므로 폰트는 `fontFaceCss()`의 `@font-face`(base64) 안에 있어야 합니다. 한글은 시스템 폰트(Apple SD Gothic Neo / Noto Sans CJK KR)로 대체됩니다.
- **Playwright**: `page.screenshot(full_page=True)`는 목업 높이를 왜곡할 수 있어 1600 검증은 뷰포트 캡처를 사용합니다. 클립보드 검증은 `context.grant_permissions(['clipboard-read','clipboard-write'])` 후 `navigator.clipboard.readText()`.

## 다음 확장 아이디어

- **템플릿 추가**: `tplPodcast`, `tplEvent`, `tplGithubRepo` 등 — `TPL_FNS`에 함수 하나 넣고 `#tplGrid`에 타일만 추가하면 캔버스·썸네일·미리보기·내보내기·`1`–`5` 키까지 자동 반영(키는 `TPL_IDS` 순서).
- **배경 고도화**: 메쉬 그라데이션(Day 8 로직 이식)·노이즈 그레인·이미지 업로드 배경(불투명 오버레이 + 텍스트 세이프 그라데이션).
- **플랫폼 추가**: Discord Embed(왼쪽 컬러 바), Notion 링크 카드, Threads — `pvX` 패턴 그대로 `PV`에 등록하고 `PV_KEYS`에 추가하면 잘림 측정·탭·그리드가 따라옵니다.
- **OG 이미지 A/B**: 여러 룩을 한 번에 PNG로 묶는 ZIP 내보내기(무압축 ZIP 직접 구현 가능), 히스토리 실행 취소(`Cmd+Z`), 상태 URL 해시 퍼머링크.
- **Next.js 동적 OG**: `next/og`의 `ImageResponse` JSX 코드 생성 탭 추가 — 템플릿 SVG를 JSX로 변환하면 서버 라우트에서 바로 사용 가능.
