---
name: datepop-pop-ui-design-system
description: 데이트팝(DatePop)의 사내 디자인 시스템 Pop UI. aqua-500 포인트 컬러, Pretendard 가변 폰트, 4px 간격 스케일, 7-variant 버튼과 코스/장소(spot) 도메인 컴포넌트를 가진 React·React Native 공용 시스템. 데이트팝 또는 Pop UI 스타일의 화면·프로토타입·컴포넌트를 만들 때 사용한다.
user-invocable: true
---

# 데이트팝 · Pop UI Design System (skill)

데이트팝 제품 UI를 일관되게 생성하기 위한 에이전트용 스킬입니다. 이 패키지의 토큰·타이포·컴포넌트
규칙을 따라 화면을 만드세요. 모든 값은 `pop-ui` 저장소 증거에서 추출되었으며 추정이 아닙니다.

## What's inside

- `DESIGN.md` — canonical 규칙(색/타입/간격/레이아웃/컴포넌트/모션/보이스/안티패턴).
- `colors_and_type.css` — 전체 토큰 CSS 변수 + Pretendard `@font-face`(실제 폰트 바인딩). 재사용 진입점.
- `fonts/PretendardVariable.woff2` — 보존된 실제 브랜드 가변 폰트.
- `assets/` — 브랜드 워드마크·앱아이콘 + foundation 아이콘(Heart/Like/Location/Calendar) SVG.
- `preview/` — 포커스 리뷰 카드(색/타입/간격/라운드/그림자/버튼/입력/브랜드에셋).
- `source_examples/` — 보존된 고신호 원본 컴포넌트 소스(Button/Checkbox/CalendarDatePicker/ImageInput/TileShell).
- `ui_kits/app/` — 실행 가능한 적용 인터페이스 키트(React JSX, 셸 합성).
- `context/` — 인테이크 증거 노트 + 소스 스냅샷(github / local-code / figma).

## Source context

- GitHub: https://github.com/datepop/pop-ui — 증거 `context/github/datepop-pop-ui.md` (`Read method: git-clone`).
- 로컬 코드: `/Users/jaewon/Company/pop-ui` — 증거 `context/local-code/pop-ui.md`.
- Figma: `PDS.fig` — `context/figma/pds.md` (바이너리, 읽을 수 있는 토큰 없음).
- 제품: 데이트팝 = 데이트 코스/장소/소셜 라이프스타일 서비스. `pop-ui` = `@pop-ui/foundation·core·editor(-core)` 모노레포.

## When to use this skill

- "데이트팝", "Pop UI", "pop-ui" 스타일의 웹/앱 화면·프로토타입·컴포넌트를 만들 때.
- aqua 포인트 + Pretendard + 깔끔한 흰 배경 카드 인터페이스가 필요할 때.
- 코스/장소(spot)·후기·이미지 업로드 같은 데이트팝 도메인 UI를 구성할 때.

## How to use

생성 전 다음 순서로 읽고 바인딩하세요:

1. `README.md` — 제품 맥락·패키지 구성·Preview Manifest 파악.
2. `DESIGN.md` — 규칙(특히 §2 색, §6 컴포넌트, §9 안티패턴).
3. `colors_and_type.css` — `:root` 토큰과 Pretendard `@font-face`를 산출물에 로드/복사.
4. `preview/` — 만들 표면과 가까운 카드로 시각 기준 확인.
5. `assets/` · `fonts/` — 실제 브랜드 마크·폰트 재사용(재드로 금지).
6. `source_examples/` — 컴포넌트 동작·prop이 필요하면 원본 TSX 참고.
7. `ui_kits/app/` — 화면 레이아웃 출발점으로 복사(역할 컴포넌트 + `window.<Name>` 노출 규칙).

규칙: 포인트 컬러는 `aqua-500` 하나, 본문/헤딩은 Pretendard, 모든 수치는 토큰에서. 산출물 카피는 한국어(ko).

## Design system highlights

- **Primary**: `aqua-500 #0fd3d8` (hover 600, active/focus 700). 화면당 절제 사용.
- **Type**: Pretendard 가변. H1 40 / H2 32 / H3 28 / H4 24 / H5 20 / 본문 16(150%) / 캡션 12·11.
- **Spacing**: 4px 베이스(4·8·12·16·20·24·32·40…). Radius 2–20 + pill. 카드 그림자 `0 8px 32px rgba(0,0,0,.04)`.
- **Button**: 7 variant(primary/primaryLine/basic/danger/warning/setting/ghost) × 3 size(sm30/md40/lg50), transition 120ms.
- **Theme**: `data-theme="light|dark"`, 시맨틱 토큰(`--fg`/`--surface`)으로 분기.
- **Domain**: editor `spot`(장소) 블록, 코스 리스트/스텝, 이미지 크롭·멀티 입력.
- **Avoid**: Storybook 스캐폴드 컬러(`#F6F9FC`)·Nunito Sans·Inter, 보라 그라데이션, 베이지 배경, 두 번째 포인트 컬러.
