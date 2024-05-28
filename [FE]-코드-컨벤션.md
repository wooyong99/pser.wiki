## [FE] 코드 컨벤션

## 변수
```javascript
const variableName = 2;

const isClicked = false;
```
- 변수는 `camelCase`로 선언한다.
- `const`를 지향하고, `var`는 절대 사용하지 않는다.
- `boolean` 타입의 변수는 `is` 접두사를 붙인다.

## 함수
```javascript
const fetchData = () => {}
```

## 모듈
```javascript
const Component = () => {}

export default Component;

export const a = () => {}
```
- 컴포넌트의 경우 `export default`를 수행한다.
- 이외에는 선언과 동시에 `export`한다.