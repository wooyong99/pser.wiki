## Git 브랜치 전략
<div align="center">
<img width="653" alt="image" src="https://github.com/wooyong99/pser/assets/85385921/b8055da8-1a3b-4bf8-9f50-a5c827a9dcfe" />
</div>

<br>

- Git Flow 방법론을 따르지만 간략화하여 `main`, `develop`, `feature` 브랜치만을 사용한다.

- 경우에 따라 `hotfix` 브랜치까지 사용한다.

<br><br>

## 브랜치 역할
|브랜치 이름|브랜치 역할|브랜치 규칙|
|---|---|---|
|main|배포 브랜치|이 브랜치에 올라오는 코드는 정상 작동해야한다.<br>완성 버전 배포|
|develop|개발 브랜치|main 브랜치에서 파생된 브랜치이다.<br>feature 브랜치에서 개발한 사항을 병합하고 다음 버전에 필요한 기능 구현이 다 병합되었을 때 main으로 병합시킨다.|
|feature|기능 개발 브랜치|develop 브랜치에서 파생되어 기능 개발을 하는 브랜치이다.<br>단위 기능을 개발하기 위한 브랜치이다.|
|hotfix|버그 수정 브랜치|main 브랜치에서 파생되어 급한 버그를 고치는 브랜치이다.|

<br><br>

## feature 브랜치 작명 형식
```
feature/[Jira 티켓번호]/[기능 요약]
```


<br><br>

## 커밋 컨벤션
```
feat : 새로운 기능 추가
fix : 버그 수정
docs : 문서 관련
style : 스타일 변경 ( 포매팅 수정, 들여쓰기 추가, ...)
refactor : 코드 리팩토링, 파일 이동, 컴포넌트 스타일 변경
test : 테스트 관련 코드
chore : 나머지 자잘한 수정 사항, 패키지 의존성 설치
```