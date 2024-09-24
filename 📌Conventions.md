## 01 코드 컨벤션

- **컴포넌트 선언 방식**
  - `export default function () {}`를 사용한다.

- **상수 변수 선언**
  - 상수 변수는 대문자 스네이크 케이스로 선언한다. (예: `GENRES`, `MAX_HEIGHT`)

- **컴포넌트 네이밍**
  - 컴포넌트는 파스칼 케이스를 사용한다. (예: `HelloWorld`)

- **프로퍼티 네이밍**
  - 프로퍼티는 카멜 케이스를 사용한다.
  ```tsx
  type User = {
    userName: string
    userAge: number
  }

- **배열 네이밍**  
  배열은 복수형으로 `datas`를 사용한다.

- **이벤트 핸들러 네이밍**  
  이벤트 핸들러는 `onClick`, `onChange`와 같이 네이밍한다.

- **불리언 변수 네이밍**  
  불리언 변수는 `isLoading`과 같이 `is`를 접두사로 사용한다.

- **함수 선언 방식**  
  일반 함수는 함수 표현식 `const a = function() {}`을 사용한다.  
  이벤트 핸들러는 화살표 함수 `const a = () => {}`를 사용한다.

- **태그 네이밍**  
  태그는 `<UserComponent>hello</UserComponent>`와 같이 파스칼 케이스를 사용한다.

- **파일 네이밍**  
  `.ts`는 일반 TypeScript 파일, `.tsx`는 JSX 문법이 포함된 파일에 사용한다.  
  리액트 문법이 들어가는 파일, 컴포넌트, 훅은 `.tsx` 확장자를 사용한다.  
  커스텀 훅은 `use` 접두사를 사용하여 `useHello.tsx`와 같이 네이밍한다.

- **폴더 네이밍**  
  폴더는 기본적으로 카멜 케이스를 사용하며, 컴포넌트 폴더일 경우에만 파스칼 케이스를 사용한다.

- **Styled-components CSS import 컨벤션**  
  스타일드 컴포넌트를 사용할 때, 스타일을 별도의 파일로 분리하고 객체로 가져오는 방식을 사용한다. 예를 들어, 스타일 파일을 `styles.js`로 만들고 다음과 같이 가져온다:
  ```javascript
  import * as S from './styles';

## 02 커밋 컨벤션

- **Feat**: 새로운 기능 추가
- **Fix**: 버그 수정
- **Docs**: 문서 수정
- **Refactor**: 코드 리펙토링
- **Chore**: 빌드 업무 수정, 패키지 매니저 수정

## 03 브랜치 네이밍 컨벤션
```
[이슈 번호]-feature/기능   ex) 3-feature/some-feature
[이슈 번호]-bug/기능   ex) 15-bug/some-error
```