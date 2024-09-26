# useFetch
`useFetch`는 주어진 URL에서 XML 데이터를 가져와 JSON으로 변환하는 React 커스텀 훅입니다.

## 사용법
```js
const { data, isLoading } = useFetch(url);
```
- `url`: 데이터를 가져올 URL을 문자열로 전달합니다.
- `data`: 가져온 데이터를 JSON 형식으로 반환합니다.
- `isLoading`: 데이터 로딩 중인 경우 `true`, 로딩이 완료되면 `false`를 반환합니다.

## 구현 세부 사항

- `useState`를 사용하여 `data`와 `isLoading` 상태를 관리합니다.
- `useEffect`를 사용하여 컴포넌트가 마운트될 때 `fetchData` 함수를 호출합니다.
- `fetchData` 함수는 다음 단계를 수행합니다:
  1. `isLoading`을 `true`로 설정하여 로딩 중임을 나타냅니다.
  2. `try-catch` 블록을 사용하여 데이터 가져오기를 시도합니다.
     - `fetch`를 사용하여 주어진 URL에서 데이터를 가져옵니다.
     - 가져온 데이터를 텍스트로 변환합니다.
     - `xml2json` 라이브러리를 사용하여 XML 텍스트를 JSON으로 변환합니다.
     - 변환된 JSON 데이터를 `data` 상태에 설정합니다.
  3. 오류가 발생하면 콘솔에 오류를 출력합니다.
  4. `finally` 블록에서 `isLoading`을 `false`로 설정하여 로딩이 완료되었음을 나타냅니다.
- `useEffect`의 의존성 배열에 `url`을 지정하여 URL이 변경될 때마다 데이터를 다시 가져옵니다.
- 제네릭(T)을 이용해 반환값의 타입을 명시적으로 지정할 수 있습니다.

## 예외 처리

- 데이터 가져오기 중에 오류가 발생하면 `catch` 블록에서 콘솔에 오류를 출력합니다.
- 오류 발생 여부와 관계없이 `finally` 블록에서 `isLoading`을 `false`로 설정하여 로딩이 완료되었음을 나타냅니다.

## 반환 값

- `data`: 가져온 데이터를 JSON 형식으로 반환합니다.
- `isLoading`: 데이터 로딩 중인 경우 `true`, 로딩이 완료되면 `false`를 반환합니다.

이 커스텀 훅을 사용하면 간편하게 XML 데이터를 가져와 JSON으로 변환할 수 있으며, 로딩 상태도 쉽게 관리할 수 있습니다.


# usePerformanceList
`usePerformanceList`는 공연 목록을 가져오는 React 커스텀 훅입니다. 주어진 요청 매개변수를 기반으로 API URL을 생성하고, `useFetch` 훅을 사용하여 데이터를 가져옵니다.

## 사용법
```js
const { data, isLoading } = usePerformanceList(params);
```
- `params`: 공연 목록을 가져오기 위한 요청 매개변수를 `PerformanceListRequestType` 타입으로 전달합니다.
- `data`: 가져온 공연 목록 데이터를 `PerformanceListResponseType` 타입으로 반환합니다.
- `isLoading`: 데이터 로딩 중인 경우 `true`, 로딩이 완료되면 `false`를 반환합니다.

## 구현 세부 사항

- `getApiUrl` 유틸리티 함수를 사용하여 요청 매개변수를 기반으로 API URL을 생성합니다.
  - `'pblprfr'`는 공연 목록 API의 엔드포인트를 나타내는 문자열입니다.
  - `params`는 `PerformanceListRequestType` 타입의 요청 매개변수입니다.
- `useFetch` 커스텀 훅을 사용하여 생성된 URL에서 데이터를 가져옵니다.
  - 제네릭 타입 `PerformanceListResponseType`을 사용하여 반환되는 데이터의 타입을 명시합니다.
- `data`와 `isLoading`을 객체로 반환하여 컴포넌트에서 사용할 수 있도록 합니다.

## 타입 정의

- `PerformanceListRequestType`: 공연 목록 요청에 필요한 매개변수의 타입을 정의합니다.
- `PerformanceListResponseType`: 공연 목록 응답 데이터의 타입을 정의합니다.

## 의존성

- `useFetch`: XML 데이터를 가져와 JSON으로 변환하는 커스텀 훅입니다.
- `getApiUrl`: 요청 매개변수를 기반으로 API URL을 생성하는 유틸리티 함수입니다.

## 반환 값

- `data`: 가져온 공연 목록 데이터를 `PerformanceListResponseType` 타입으로 반환합니다.
- `isLoading`: 데이터 로딩 중인 경우 `true`, 로딩이 완료되면 `false`를 반환합니다.

이 커스텀 훅을 사용하면 주어진 요청 매개변수를 기반으로 공연 목록을 간편하게 가져올 수 있으며, 로딩 상태도 쉽게 관리할 수 있습니다.

