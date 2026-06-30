# Pop UI · 적용 인터페이스 키트 (ui_kits/app)

데이트팝 웹 제품 셸을 Pop UI 토큰/컴포넌트 규칙으로 조립한 **실행 가능한** React 예제입니다.
`index.html`을 브라우저에서 열면(또는 미리보기로 렌더하면) 합성된 인터페이스가 마운트됩니다.

## Structure (구조)

```
ui_kits/app/
├─ index.html              # 실행 진입점. React/ReactDOM/Babel 로드 + colors_and_type.css 토큰 로드
│                          #   + 임베드된 <style> 제품 클래스 + components/*.jsx 로드 후 <App/> 마운트
└─ components/
   ├─ App.jsx              # 앱 셸(app shell). 아래 역할 컴포넌트를 하나의 product-like 화면으로 조합
   ├─ Sidebar.jsx          # 좌측 네비게이션 레일(navigation). foundation 아이콘 모델링, aqua-500 활성 강조
   ├─ CourseList.jsx       # 추천 코스 list rail. 선택 상태 + 관심 하트
   ├─ ChatArea.jsx         # 메인 워크스페이스(chat area). 코스 spot 스텝 + 후기 메시지 스레드 조합
   ├─ MessageBubble.jsx    # 후기/코멘트 메시지(message bubble) 컴포넌트
   └─ Composer.jsx         # 하단 입력 바(input bar). editor 인라인 툴바 + primary 등록 버튼
```

## Component files (역할별)

| 파일 | 역할(role) | 비고 |
| --- | --- | --- |
| `App.jsx` | app shell | `Sidebar`·`CourseList`·`ChatArea`·`MessageBubble`·`Composer`를 직접 조합, 상태 보유 |
| `Sidebar.jsx` | navigation | 코스/관심/지도/플랜/메시지 메뉴, 활성 aqua 강조, 사용자 풋터 |
| `CourseList.jsx` | list rail | 추천 코스 카드 목록, 선택/하트 |
| `ChatArea.jsx` | chat area (main workspace) | spot(장소) 스텝 + 후기 스레드. `MessageBubble`을 합성 |
| `MessageBubble.jsx` | message bubble | 작성자 아바타 + 본문 + 좋아요 |
| `Composer.jsx` | input bar | bold/italic/hashtag/spot 툴바 + 등록 버튼, 작성 인터랙션 |

## Usage (동작 방식 · 재사용 워크플로)

- 각 컴포넌트 파일은 정의 후 `window.<Name> = <Name>` / `globalThis.<Name> = <Name>`으로 브라우저 전역에 노출합니다.
- `index.html`은 `components/*.jsx`를 `<script type="text/babel">`로 순서대로 로드하고,
  마지막에 `const { App } = window;`로 셸을 받아 `ReactDOM.createRoot(...).render(<App/>)`로 마운트합니다.
- `App.jsx`는 `window`에서 역할 컴포넌트를 구조분해해 조합하며, 코스 선택/후기 작성 등
  실제 상태(`React.useState`)를 가진 인터랙션을 포함합니다.
- 새 화면을 만들 때:
  1. 이 키트를 레이아웃 출발점으로 복사합니다.
  2. `../../colors_and_type.css`를 항상 먼저 로드해 토큰·Pretendard 폰트를 바인딩합니다.
  3. 제품 클래스는 **토큰만 소비**하도록 작성합니다(원색 하드코딩 금지).
  4. 새 역할 컴포넌트는 같은 `window.<Name>` 노출 규칙을 따르고 `index.html` 로드 목록에 추가합니다.

> Reuse in English: **copy** this kit as a starting layout, **import** the token CSS first, **compose** new role
> components through `window.<Name>`, and **build** the screen by reusing the existing classes — do not hardcode colors.

## Design notes (디자인 노트)

- **포인트 컬러**는 `aqua-500` 하나. 활성 네비/선택 카드/Primary 버튼/spot 인덱스에만 사용.
- **버튼**은 DESIGN.md의 variant 규칙(`primary`/`basic` 등)과 사이즈(md 40px, radius 6)를 그대로 따릅니다.
- **카드**는 흰 surface + `gray-100` 보더 + `radius-300` + `--shadow-card`.
- **반응형**: 1080px 이하에서 코스 레일을 접고 사이드바를 아이콘 전용 72px로 축소.

> In English: every layout consumes Pop UI **tokens** (colors, typography, spacing, radius) from
> `../../colors_and_type.css`; the **source** for components is the `pop-ui` repository listed below.

## Source basis (소스 기반)

- `Sidebar` 아이콘: `@pop-ui/foundation`의 IconHome/IconHeart/IconLocation/IconCalendar/IconChat SVG path 모델링.
- `Composer`: `@pop-ui/editor`의 인라인 포맷(bold/italic/hashtag) + `spot` 장소 블록 개념.
- `ChatArea`의 spot 스텝: `@pop-ui/editor-core`의 `ISpotElement`(spotName/spotAddress/spotThumbnail) 구조 기반.
- 버튼·입력 동작: `source_examples/`의 `Button.stories.tsx`, `Checkbox.stories.tsx`, `CalendarDatePicker/index.tsx` 참고.
