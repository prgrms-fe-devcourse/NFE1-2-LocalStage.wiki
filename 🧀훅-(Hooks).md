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


# usePList
`usePList`는 공연 목록을 가져오는 React 커스텀 훅입니다. 주어진 요청 매개변수를 기반으로 API URL을 생성하고, `useFetch` 훅을 사용하여 데이터를 가져옵니다.

## 사용법
```js
const { data, isLoading } = usePList(params);
```
- `params`: 공연 목록을 가져오기 위한 요청 매개변수를 `PListRequestType` 타입으로 전달합니다.
- `data`: 가져온 공연 목록 데이터를 `PListResponseType` 타입으로 반환합니다.
- `isLoading`: 데이터 로딩 중인 경우 `true`, 로딩이 완료되면 `false`를 반환합니다.

## 구현 세부 사항

- `getApiUrl` 유틸리티 함수를 사용하여 요청 매개변수를 기반으로 API URL을 생성합니다.
  - `'pblprfr'`는 공연 목록 API의 엔드포인트를 나타내는 문자열입니다.
  - `params`는 `PListRequestType` 타입의 요청 매개변수입니다.
- `useFetch` 커스텀 훅을 사용하여 생성된 URL에서 데이터를 가져옵니다.
  - 제네릭 타입 `PListResponseType`을 사용하여 반환되는 데이터의 타입을 명시합니다.
- `data`와 `isLoading`을 객체로 반환하여 컴포넌트에서 사용할 수 있도록 합니다.

## 타입 정의

- `PListRequestType`: 공연 목록 요청에 필요한 매개변수의 타입을 정의합니다.
- `PListResponseType`: 공연 목록 응답 데이터의 타입을 정의합니다.

## 의존성

- `useFetch`: XML 데이터를 가져와 JSON으로 변환하는 커스텀 훅입니다.
- `getApiUrl`: 요청 매개변수를 기반으로 API URL을 생성하는 유틸리티 함수입니다.

## 반환 값

- `data`: 가져온 공연 목록 데이터를 `PListResponseType` 타입으로 반환합니다.
- `isLoading`: 데이터 로딩 중인 경우 `true`, 로딩이 완료되면 `false`를 반환합니다.

이 커스텀 훅을 사용하면 주어진 요청 매개변수를 기반으로 공연 목록을 간편하게 가져올 수 있으며, 로딩 상태도 쉽게 관리할 수 있습니다.

# useAward
`useAward`는 수상작 목록을 조회하는 React 커스텀 훅입니다. 주어진 요청 매개변수를 기반으로 API URL을 생성하고, 이를 통해 수상작 정보를 가져옵니다.

## 사용법
```js
const { data, isLoading } = useAward(params);
```
- **params**: 수상작 목록 조회에 필요한 요청 매개변수를 전달합니다 (`AwardRequestType`).
- **data**: 수상작 목록 데이터를 반환합니다 (`AwardResponseType`).
- **isLoading**: 데이터가 로딩 중이면 true, 완료되면 false를 반환합니다.

## 구현 세부 사항

- **API URL 생성**: 
  - **getApiUrl** 함수로 API URL 생성 (`'pblprfr'`)
  - **params**는 요청 매개변수로 사용됩니다 (`AwardRequestType`)
  
- **데이터 Fetching**: 
  - **useFetch** 훅으로 URL에서 데이터 가져오기
  - 제네릭 타입 **AwardResponseType** 명시

## 의존성

- **useFetch**: XML 데이터를 JSON으로 변환하는 커스텀 훅
- **getApiUrl**: API URL 생성 유틸리티 함수

## 반환 값

- **data**: 수상작 목록 데이터 (`AwardResponseType`)
- **isLoading**: 데이터 로딩 상태 (boolean)

# useBoxOffice
`useBoxOffice`는 예매 상황판 정보를 조회하는 React 커스텀 훅입니다. 주어진 요청 매개변수를 기반으로 API URL을 생성하고, 이를 통해 예매 정보를 가져옵니다.

## 사용법
```js
const { data, isLoading } = useBoxOffice(params);
```
- **params**: 예매 상황판 조회에 필요한 요청 매개변수를 전달합니다 (`BoxOfficeRequestType`).
- **data**: 예매 상황판 데이터를 반환합니다 (`BoxOfficeResponseType`).
- **isLoading**: 데이터가 로딩 중이면 true, 완료되면 false를 반환합니다.

## 구현 세부 사항

- **API URL 생성**: 
  - **getApiUrl** 함수로 API URL 생성 (`'pblprfr'`)
  - **params**는 요청 매개변수로 사용됩니다 (`BoxOfficeRequestType`)
  
- **데이터 Fetching**: 
  - **useFetch** 훅으로 URL에서 데이터 가져오기
  - 제네릭 타입 **BoxOfficeResponseType** 명시

## 의존성

- **useFetch**: XML 데이터를 JSON으로 변환하는 커스텀 훅
- **getApiUrl**: API URL 생성 유틸리티 함수

## 반환 값

- **data**: 예매 상황판 데이터 (`BoxOfficeResponseType`)
- **isLoading**: 데이터 로딩 상태 (boolean)

# useFacilityDetail
`useFacilityDetail`는 공연 시설 상세 정보를 조회하는 React 커스텀 훅입니다. 주어진 요청 매개변수를 기반으로 API URL을 생성하고, 이를 통해 시설 정보를 가져옵니다.

## 사용법
```js
const { data, isLoading } = useFacilityDetail(params);
```
- **params**: 공연 시설 상세 조회에 필요한 요청 매개변수를 전달합니다 (`FacilityDetailRequestType`).
- **data**: 시설 상세 정보를 반환합니다 (`FacilityDetailResponseType`).
- **isLoading**: 데이터가 로딩 중이면 true, 완료되면 false를 반환합니다.

## 구현 세부 사항

- **API URL 생성**: 
  - **getApiUrl** 함수로 API URL 생성 (`'pblprfr'`)
  - **params**는 요청 매개변수로 사용됩니다 (`FacilityDetailRequestType`)
  
- **데이터 Fetching**: 
  - **useFetch** 훅으로 URL에서 데이터 가져오기
  - 제네릭 타입 **FacilityDetailResponseType** 명시

## 의존성

- **useFetch**: XML 데이터를 JSON으로 변환하는 커스텀 훅
- **getApiUrl**: API URL 생성 유틸리티 함수

## 반환 값

- **data**: 시설 상세 정보 (`FacilityDetailResponseType`)
- **isLoading**: 데이터 로딩 상태 (boolean)

# usePDetail
`usePDetail`는 공연 상세 정보를 조회하는 React 커스텀 훅입니다. 주어진 요청 매개변수를 기반으로 API URL을 생성하고, 이를 통해 공연 정보를 가져옵니다.

## 사용법
```js
const { data, isLoading } = usePDetail(params);
```
- **params**: 공연 상세 조회에 필요한 요청 매개변수를 전달합니다 (`PDetailRequestType`).
- **data**: 공연 상세 정보를 반환합니다 (`PDetailResponseType`).
- **isLoading**: 데이터가 로딩 중이면 true, 완료되면 false를 반환합니다.

## 구현 세부 사항

- **API URL 생성**: 
  - **getApiUrl** 함수로 API URL 생성 (`'pblprfr'`)
  - **params**는 요청 매개변수로 사용됩니다 (`PDetailRequestType`)
  
- **데이터 Fetching**: 
  - **useFetch** 훅으로 URL에서 데이터 가져오기
  - 제네릭 타입 **PDetailResponseType 명시**

## 의존성

1. *useFetch*: XML 데이터를 JSON 으로 변환하는 커스텀훅  
2. *getApiUrl*: 요청 매개변수를 기반으로 API Url 을 생성하는 유틸리티 함수  

## 반환값 

1. *data*: 공연상세정보(`PDetailResponseType`)  
2. *isLoaidng*: 데이터가 로딩중이면 true , 완료되면 false 를 반화함 

# usePStatistics
*usePStatistics* 는 공연별 통계정보를 조회하는 React 커스텀훅 입니다 . 주어진요청매개변수를 기반으로 Api Url을 생성하고 , 이를 통해 통계 정보를가져옵니다 .

### 사용법  
```js
const { data, isLoading } = usePStatistics(params);
```
1 . *params* :공연별통계조회 에필요한요청매개변수 를전달 합니다 ( *PStatisticsRequestType* ) .   
2 . *data* :통계정보 를반환 합니다 ( *PStatisticsResponseType* ) .   
3 . *isLoaidng* :데이터 가로 딩중 이면 true , 완료 되면 false 를반환 합니다 .   

### 구현세부사항 

1 . *API Url생성* :    
    a . *getApiUrl* 함수 로 Api Url생성 ( 'pblprfr')    
    b . *params* 는요청매개 변수 로사용 됩니다 ( *PStatisticsRequesttype*)   

2 . *데이터 Fetching*    
    a . *useFetch* 훅 으로 Url 에서데이터 가저 오기    
    b . 제네릭타입 *pstatisticsresponsetype명시*   

### 의존성 

1 . *useFetch*: XML 데이터를 JSON 으로 변환 하는 커스텀훅   
2 . *getapiurl*:요청매 개 변수 를기반 으로 Api Url 을생 성하 는유 틸리 티함수   

### 반환값  

1 . *da ta*:통계정보 ( *pstatisticsresponsetype*)   
2 . *isl oaidng*:데이터 가로 딩중 이면 true , 완 료되 면 false 를반 화함   

이모 든커 스 텀훅 은특정한유 형 의데이터 를쉽게조회 할수있 도록 설계 되어있 으며 , 각자의역 할 에맞게다양 한형태 의정보 들 을제 공합 니다 .