## 리액트에서 FontAwesome 아이콘 사용하기
아래 형식과 같이 작성하면 됩니다.
![{3BAB3234-DC7D-4E1F-80E3-1F2FF188B668}](https://github.com/user-attachments/assets/88025520-eb9a-4379-b963-e029c8bf3ad4)
### 참고사항
![{257D4597-890F-442E-A2E6-B3D18AB778B5}](https://github.com/user-attachments/assets/9c7f2b2c-3727-445e-82fe-664132abc2d7)
- 위처럼 같은 faCalendar에도 regular, solid가 있음
- regular은 속이 빔 & solid는 내부가 꽉 참


## FontAwesome 아이콘 styled-components로 받아와 사용하기
```ts
export const StyledFontAwesomeIcon = styled(FontAwesomeIcon)<{ isRangked?: boolean; isSearch?: boolean }>`
  cursor: pointer;
  ...
`;
```
```tsx
return <S.StyledFontAwesomeIcon icon={faUser} />
```