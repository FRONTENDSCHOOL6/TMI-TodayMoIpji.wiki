## :memo: 커밋 컨벤션

| Git Imoji          | Tag Name | Description                                           |
| ------------------ | -------- | ----------------------------------------------------- |
| :tada:             | Tada     | 프로젝트 시작                                         |
| :sparkles:         | Feat     | 새로운 기능 추가                                      |
| :bug:              | Fix      | 버그수정                                              |
| :art:              | Style    | 코드 포맷 변경, 세미 콜론 누락, 코드 수정이 없는 경우 |
| :lipstick:         | Design   | CSS 등 사용자 UI 변경 및 설계                         |
| :recycle:          | Refactor | 코드 리팩토링                                         |
| :memo:             | Docs     | 문서 수정                                             |
| :package:          | Chore    | 빌드 업무, 패키지 매니저, 패키지 관지라 구성 등 수정  |
| :rotating_light:   | Lint     | eslintrc 수정 및 린트 에러 수정                       |
| :rocket:           | Deploy   | 빌드 및 배포 작업                                     |
| :white_check_mark: | Test     | 테스트 코드, 리팩토링 테스트 코드 추가                |
| :truck:            | Rename   | 파일 혹은 몰더명 수정하거나 옮기는 작업만 한 경우     |
| :fire:             | Remove   | 파일을 삭제하는 작업만 한 경우                        |

## :memo:코딩 컨벤션
코드 블록을 들여쓸 때는 보통 2 스페이스 또는 4 스페이스 들여쓰기를 사용.
함수 내보낼 땐 기본 내보내기

### [네이밍 컨벤션]

- 컴포넌트 이름은 `🅿️ascalCase`.<br/>
- 변수, 함수, 인스턴스는 `camelCase🐪`.<br/>
- 컴포넌트에 전달되는 props 이름은 userName 대신에 `username`을 사용.<br/>
- 이벤트 핸들러 메서드는 "handle" 접두사를 붙이고 그 뒤로는 `camelCase🐪`.<br/>
- 상태 변수(State)의 이름은 예를 들어, `count`와 `setCount`와 같은 형태로 작성.<br/>
- 함수명은 `동사 + 명사` 형태로 작성.<br/>
- boolean 변수의 경우 `조동사 + flag` (ex: isNum, HasNum)<br/>
- 상수명 `대문자 + 스네이크 표기법🐍` 사용 (ex: CONSTANT_NAME)<br/>

---
### [파일 네이밍]

- 컴포넌트 파일을 담는 폴더명과 컴포넌트 파일명은 `🅿️ascalCase`. (컴포넌트가 아닌 파일 이름은 `camelCase🐪`)<br/>
- 컴포넌트일 경우만 .jsx 확장자를 사용한다. (그 외에는 .js)<br/>
- customHook을 사용하는 경우에는 `use + 함수명`<br/>

---
### [API 요청함수]
```js
const fetchProducts = () => {}

// product 추가

const createProduct = () => {}

// product 수정

const updateProduct = () => {}

// product 삭제(1개)

const deleteProduct = () => {}

// products 삭제(모두)

const removeProduct = () => {}
```

---
### [코드 작성 규칙]

- 라우트가 되는 페이지는 `export default` 사용<br/>
- 컴포넌트는 `export`<br/>
- 콜백함수 화살표 함수로 작성<br/>
- 비동기 로직 처리시에는 `async/await` axios 사용