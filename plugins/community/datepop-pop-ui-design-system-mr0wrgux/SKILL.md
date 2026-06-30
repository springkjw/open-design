# 데이트팝 (DatePop) · Pop UI Design System

데이트팝 서비스의 사내 디자인 시스템 `pop-ui`를 Open Design에서 재사용 가능한 패키지로 추출한 워크스페이스입니다.
다른 프로젝트는 이 패키지의 토큰·타이포·컴포넌트 규칙을 디자인 방향으로 사용할 수 있습니다.

> **Canonical source of truth는 [`DESIGN.md`](./DESIGN.md)** 입니다. 토큰 값은 [`colors_and_type.css`](./colors_and_type.css)에 바인딩되어 있습니다.

---

## Product Overview

This package captures **DatePop (데이트팝)** — a Korean lifestyle product for dating courses, places, and social
features — and its in-house design system, **Pop UI**. Pop UI is a shared React (web) and React Native component
platform that provides design tokens, 112+ icons, form and editor components, and a Mantine-abstracted provider.
The primary UI surfaces it supports include the `PopUiProvider` theme shell, the Button system, form and date-picker
inputs, image/multi-item upload, and a Slate-based editor with a `spot` (place) block for date-course content.

**데이트팝(DatePop)** 은 데이트 코스·장소·소셜을 다루는 한국형 라이프스타일 서비스입니다.
**`pop-ui`** 는 그 서비스 전반에서 쓰이는 **React(웹) / React Native 공용 디자인 시스템 라이브러리**로,
Lerna + Vite + Storybook 모노레포로 관리됩니다. (출처: `packages/*/README.md`, `package.json`)

### 패키지 구성 (소스 근거)

| 패키지 | 역할 |
| --- | --- |
| `@pop-ui/foundation` | 디자인 토큰(`token.json`), 112+ 아이콘, 일러스트. 웹/RN 공용 SVG. |
| `@pop-ui/core` | React 컴포넌트(Button, TextField, Checkbox, Radio, toast, DatePicker, CalendarDatePicker, Dropdown, ImageInput, Modal). Mantine을 완전 추상화한 `PopUiProvider`. |
| `@pop-ui/editor-core` | Slate AST 순수 타입·유틸(런타임 무관). 블록: p/h1–h3/list/img/a/hr/blockquote/`spot`. |
| `@pop-ui/editor` | Slate 기반 본문 에디터(`<Editor>`, `<BlockRenderer>`) + 훅·클립보드·HTML 페이스트. |

### 주요 UI 표면 (소스 근거)

- **`PopUiProvider`** — CSS 변수 주입 + Mantine + Notifications 통합, `data-theme` light/dark 토글.
- **Button** — 7 variant(primary/primaryLine/basic/danger/warning/setting/ghost) × 3 size(sm30/md40/lg50).
- **입력/선택** — TextField, Checkbox(aqua-500 체크), Dropdown, CalendarDatePicker(날짜·요일 제외, `ko` 로케일).
- **이미지/멀티 입력** — ImageInput(크롭, `react-easy-crop`), MultiItemInput TileShell(dnd-kit 정렬).
- **에디터** — `spot` 장소 블록 등 데이트 코스 도메인 블록을 가진 본문 에디터.

### 핵심 비주얼 (소스 근거)

- 시그니처 컬러 **aqua-500 `#0fd3d8`** (`mantineTheme.ts`의 `primaryColor: 'aqua'`, `primaryShade: 5`).
- 본문 폰트 **Pretendard** 가변 폰트 (실제 `PretendardVariable.woff2` 보존).
- 4px 베이스 간격, radius 2–20 + pill, `0 8px 32px rgba(0,0,0,.04)` 카드 그림자.

---

## Source References

| 종류 | 위치 | 증거 노트 |
| --- | --- | --- |
| GitHub 저장소 | https://github.com/datepop/pop-ui | `context/github/datepop-pop-ui.md` (+ `context/github/datepop-pop-ui/files/`) |
| 로컬 코드 | `/Users/jaewon/Company/pop-ui` | `context/local-code/pop-ui.md` (+ `context/local-code/pop-ui/files/`) |
| Figma | `PDS.fig` | `context/figma/pds.md` (바이너리라 읽을 수 있는 토큰 없음) |

> GitHub 인테이크는 `Read method: git-clone`(this-device)로 수행되었습니다 — 1차 증거.
> 모든 토큰은 위 스냅샷의 `token.json` / `colors.ts` / `*.scss`에서 직접 추출했으며 URL 추정이 아닙니다.

---

## Package Contents

```
ds-design-system/
├─ DESIGN.md                 # ★ canonical 규칙 문서 (색/타입/간격/컴포넌트/모션/보이스/안티패턴)
├─ README.md                 # (이 파일) 재사용 가이드 + Product Overview + Preview Manifest
├─ SKILL.md                  # 에이전트용 스킬 엔트리
├─ colors_and_type.css       # 모든 토큰 + Pretendard @font-face 바인딩 (재사용 진입 CSS)
├─ fonts/
│  └─ PretendardVariable.woff2   # 실제 브랜드 가변 폰트 (byte-for-byte 보존)
├─ assets/                   # 보존된 브랜드 마크 + foundation 아이콘 SVG
│  ├─ wordmark-datepop.svg · app-icon.svg
│  └─ icon-heart.svg · icon-like.svg · icon-location.svg · icon-calendar.svg
├─ preview/                  # 리뷰용 포커스 카드 (아래 Preview Manifest 참고)
├─ source_examples/          # 보존된 고신호 원본 컴포넌트 소스 (TSX 그대로)
├─ ui_kits/app/              # 실행 가능한 적용 인터페이스 키트 (React JSX)
└─ context/                  # 인테이크 증거 노트 + 소스 스냅샷 (github / local-code / figma)
```

> 이 저장소는 컴포넌트 라이브러리(Electron 런타임 아님)이므로 설치/트레이 아이콘 등
> `build/` 런타임 에셋이 캡처되지 않았습니다. 따라서 `build/` 디렉터리는 두지 않고,
> 대신 실제 브랜드 마크·foundation 아이콘 SVG와 폰트 파일을 `assets/`·`fonts/`에 보존했습니다.

### source_examples (보존된 원본 컴포넌트)

- `source_examples/packages/core/src/components/Button/Button.stories.tsx`
- `source_examples/packages/core/src/components/Checkbox/Checkbox.stories.tsx`
- `source_examples/packages/core/src/components/CalendarDatePicker/index.tsx`
- `source_examples/packages/core/src/components/CalendarDatePicker/CalendarDatePicker.stories.tsx`
- `source_examples/packages/core/src/components/ImageInput/ImageInputCropModal.tsx`
- `source_examples/packages/core/src/components/shared/MultiItemInput/TileShell.tsx`
- `source_examples/packages/editor-core/src/utils/constants.ts`

---

## Preview Manifest

리뷰어는 우측 **Design System** 탭에서 아래 카드를 확인합니다. 각 카드는 `colors_and_type.css` 토큰을 직접 로드합니다.

| 카드 경로 | 무엇을 확인하나 | 입증하는 소스 근거 |
| --- | --- | --- |
| `preview/colors-primary.html` | Aqua primary 램프 50–900, primaryShade(500) 표시 | `token.json → aqua`, `mantineTheme.ts` |
| `preview/colors-theme-light.html` | Light 의미 토큰(surface/text/status) + 예시 카드 | `cssVariables.ts`, `token.json` 시맨틱 |
| `preview/colors-theme-dark.html` | `data-theme="dark"` 시맨틱 리매핑 + dark surface 카드 | `ThemeProvider.tsx`, `cssVariables.ts` |
| `preview/typography-specimens.html` | H1–C2 타입 스케일 + Pretendard 웨이트(실제 폰트 렌더) | `token.json → global.web`, `fonts/PretendardVariable.woff2` |
| `preview/spacing-tokens.html` | 4px 베이스 간격 스케일 막대 시각화 | `token.json → spacing-*` |
| `preview/spacing-radius.html` | border-radius(2–20, full) + border-width(1–8) 견본 | `token.json → border-radius / border-width` |
| `preview/spacing-shadows.html` | 카드/팝 그림자 토큰 두 종 | `token.json → shadow-dashboard-card` |
| `preview/components-buttons.html` | Button 7 variant × 3 size + hover/active/disabled 상태 | `Button/styles.module.scss`, `Button/type.ts` |
| `preview/components-inputs.html` | TextField·Checkbox·Dropdown, aqua-500 포커스/체크 | `Checkbox/styles.module.scss`, `Dropdown/styles.module.scss` |
| `preview/brand-assets.html` | 보존된 워드마크·앱아이콘·foundation 아이콘 SVG + Pretendard 견본 (실제 파일 `<img>`/`@font-face` 로드) | `assets/*.svg`, `fonts/PretendardVariable.woff2`, `foundation/src/icons` |

---

## Reuse Workflow

새 프로젝트에서 이 디자인 시스템으로 생성할 때:

1. **읽기 순서**: `DESIGN.md` → `colors_and_type.css` → 관련 `preview/*` → 필요한 `source_examples/*` / `ui_kits/app/`.
2. **토큰 바인딩**: 첫 `<style>`/스타일시트에 `colors_and_type.css`를 로드하거나 `:root` 변수를 그대로 복사. Pretendard `@font-face`도 함께.
3. **컬러 규칙**: 포인트는 `aqua-500` 하나만. 상태색은 red/orange/green/blue-500 시맨틱 토큰 사용. Storybook 스캐폴드 컬러(`#F6F9FC` 등) 금지.
4. **컴포넌트**: 버튼/입력은 DESIGN.md의 variant·size·radius 규칙을 따르고, 필요하면 `ui_kits/app/components/`를 출발점으로 복사.
5. **검증**: 산출물이 안티패턴(§9)을 피하는지, 모든 값이 토큰에서 나오는지 확인.

## Provenance

Formalized by Open Design from candidate 3fb51ecb-89bd-4b2e-9e59-885346ff3392.
