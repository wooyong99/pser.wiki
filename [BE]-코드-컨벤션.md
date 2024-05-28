## [BE] 코드 컨벤션
[우아한테크코스 Java Style Guide](https://github.com/woowacourse/woowacourse-docs/tree/main/styleguide/java)를 기준으로 작성했습니다.

#### Domain 구조
```
pser
ㄴ controller
ㄴ service
ㄴ domain
ㄴ repository
ㄴ dto
...
```

#### 패키지 이름
```java
package com.pser.domi (o)
package com.pser.domain_module (x)
package com.pser.domainController (o)
```
- 패키지 이름은 가능하면 `소문자`로 짓는다. 
- _는 사용하지 않으며, 불가피하게 연결된 단어를 사용해야하는 경우는 `camelCase`로 표현한다.

#### 상태 정보 변수
```java
private boolean isXXX;
```
- 상태에 대한 정보를 표현할 때는 `isXXX`로 네이밍을 짓는다.

#### Repository 이름
```java
public interface XXXDao {}
```
- Domain구조를 따르면서 Repository 계층은 `XXXDao`로 네이밍을 짓는다.

#### Repository Custom Interface
```java
public interface TestDao implements JpaRepository<T,ID> {}

public interface TestDaoCustom {}

public interface TestDaoImpl implements TestDaoCustom {}
```
- QueryDsl을 사용하기 위해 새로운 커스텀 interface를 생성할 때, Repository 이름에 `XXXDaoCustom`을 붙여 네이밍을 짓는다.
- 커스텀 interface를 구현 클래스는 Repository 이름에 `XXXDaoImpl`을 붙여 네이밍을 짓는다. 
