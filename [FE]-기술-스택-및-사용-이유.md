## [FE] 기술 스택 및 사용 이유

<div align="center">
<img width="811" alt="image" src="https://github.com/wooyong99/pser/assets/85385921/27401f8e-939d-4300-aefd-78a3f46168aa">
</div>

<br>

## JavaScript
- 적은 개발 경험과 JavaScript에 익숙하다는 점을 고려했을 때, TypeScript로 프로젝트를 진행하는 방향은 러닝커브가 높다고 판단하여 사용했습니다.

<br>

## React
- 적은 개발 경험을 고려해서 Vue.js 프레임워크를 사용할 수 있었지만, TyScript의 사용으로 Vue.js 보다는 React의 시장이 커지고 있다는 점을 생각해보았을 때 팀원들의 개인역량 향상을 위해 선택했습니다.
- 현재 많은 대규모 기업들에서는 Vue.js보다 React를 표준으로 사용되고 있으며, 더 큰 커뮤니티와 생태계를 가지고 있어서 선택했습니다.

<br>

## Tailwind CSS
- 유틸리 클래스를 조합하여 커스터 마이징을 진행하기 위해 사용했습니다.
- 팀원들 간, 클래스 이름이 BootStrap보다 직관적이다라는 의견을 통해 Tailwind를 사용했습니다. 
- 이처럼 프로젝트의 디자인 요소를 세밀하게 조정하고 커스터마이징하기 위해 Tailwind를 사용했습니다.

<br>

## Axios
- `then`체인을 통해 응답처리하는 `fetch`보다 `async/await` 구문을 통해 더 간단하다고 판단하여 사용했습니다.
- `axios`는 `fetch`보다 구형 브라우저에서도 호환성이 뛰어나기 때문에 선택했습니다.
- `JSON.strinfy`나 ,`response.json()`을 호출할 필요 없이 JSON 데이터를 자동으로 변환해주기 때문에 사용했습니다. 

