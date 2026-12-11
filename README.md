# Juno's 포트폴리오

HTML, CSS, JavaScript 만으로 만든 반응형 개인 포트폴리오 웹사이트입니다.

## 링크

- 배포된 사이트 : https://joono0609.github.io/portfolio/
- GitHub 저장소 : https://github.com/joono0609/portfolio

## 사용 기술

| 구분 | 내용 |
|---|---|
| 마크업 | HTML5 (시맨틱 태그) |
| 스타일 | CSS3 (CSS 변수, Flexbox, Grid, 미디어 쿼리, transition, @keyframes) |
| 동작 | JavaScript ES6+ (화살표 함수, 구조분해 할당, 템플릿 리터럴, `map` / `forEach`, `fetch` + `async/await`) |
| 배포 | GitHub Pages |
| 개발 환경 | VS Code, Live Server(Extension 에서 설치), Git / GitHub |

## 기준값

| 기능 | 기준값 |
|---|---|
| 맨 위로 버튼 | 스크롤 **300px** 이상 |
| 헤더 배경 변경 | 스크롤 **60px** 이상 |
| 스크롤 애니메이션 threshold | 0.2 |
| 반응형 구분지점 | **768px**(모바일), **1024px**(데스크톱) |
| Hero 글자크기  | **44px**(모바일), **56px**(데스크톱) |

## 폴더 구조

```
portfolio/
├── index.html          # 메인 페이지
├── css/
│   └── style.css       # 스타일시트
├── js/
│   └── main.js         # JavaScript
├── images/             # 프로필 사진, 스크린샷
└── README.md
```

## 실행 방법

1. 이 저장소를 내려받거나 `git clone`으로 복제합니다.
2. VS Code로 폴더를 엽니다.
3. `index.html`에서 마우스 오른쪽 클릭 → **Open with Live Server**를 선택합니다.


## 주요 기능

- **반응형 레이아웃**: 모바일 먼저 작성하고, 768px(태블릿)과 1024px(데스크톱)에서 레이아웃이 바뀝니다.
- **햄버거 메뉴**: 데스크톱에서 메뉴가 숨겨지고, 모바일에서는 ☰ 이 보이고 ☰ 버튼을 누르면 열리고 닫힙니다.
- **부드러운 스크롤**: 메뉴를 누르면 해당 섹션으로 스르륵 이동합니다.
- **스크롤 탑 버튼**: 아래로 내려가면 나타나고, 누르면 맨 위로 올라갑니다.
- **내비게이션 스타일 변경**: 스크롤하면 내비게이션에 배경색과 그림자가 생깁니다.
- **다크 모드**: 버튼으로 전환하고, 선택은 `localStorage`에 저장되어 새로고침 후에도 유지됩니다.
- **스크롤 애니메이션**: `Intersection Observer`로 섹션이 화면에 들어올 때 부드럽게 나타납니다.
- **문의 폼 유효성 검사**: 필수값, 이메일 형식, 메시지 길이를 검사하고 입력칸 근처에 에러 메시지를 보여줍니다.
- **GitHub API 연동**: 내 저장소 목록을 가져와 카드로 보여주고, 로딩 / 성공 / 에러(재시도 버튼) / 빈 상태를 모두 처리합니다.

## 스크린샷

### 데스크톱 

![데스크톱](images/screenshot-desktop.png)

### 모바일(F12 에서 모바일 모드변경 후)

![모바일](images/screenshot-mobile.png)

### 다크모드

![다크모드](images/screenshot-dark.png)

### 프로젝트(GitHub API 연결)

![프로젝트연결](images/screenshot-projects.png)


## 과제 반드시 알아야 할 사항

- **시맨틱 태그**: `header`, `nav`, `main`, `section`, `article`, `footer`로 각 영역의 나누어 작성하게 하며, 이는 검색 엔진 최적화, 웹 접근성 향상, 개발자 간 소통 용이성 증대
- **Flexbox와 Grid**: 한 줄 배치(내비게이션 바)에는 Flexbox를, 카드처럼 여러 줄과 여러 칸이 필요한 배치(Skills, Projects)에는 Grid 사용
- **DOM과 이벤트**: `querySelector`로 요소를 찾고, `addEventListener`로 이벤트를 연결해서, 클릭이나 스크롤 같은 사용자의 행동에 반응
- **이벤트 → 상태 → 화면**: 모든 기능을 이 흐름으로 만들었습니다.
  - 다크 모드: 버튼 클릭 → 테마 상태 변경 → `data-theme` 속성이 바뀌며 문서트리의 가장 상위요소가 바뀌어 화면 전체 색이 변경됨 
  - GitHub API: 요청 → 로딩 / 성공 / 에러 / 빈 상태로 `state`가 바뀌고, `renderProjects()`가 상태에 맞게 화면을 다시 그립니다.
  - 문의 폼: 입력 또는 제출 → 오브젝트별 유효성 판정 → 에러 메시지 표시 / 숨김
- **비동기 처리**: `fetch`와 `async/await`로 데이터를 가져오고, `try/catch`와 `response.ok`로 실패(403 요청 제한, 404, 네트워크 오류 등)