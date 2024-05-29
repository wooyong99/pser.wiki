## [BE] 기술스택 및 사용 이유
<div align="center">
<img width="765" alt="image" src="https://github.com/wooyong99/pser/assets/85385921/bfbcd628-68b4-42f2-9ccb-6189d437caa9">
</div>



## 추가 사항
r2dbc, elastic search, spring webflux, quartz

## Java 17 & Spring Boot 3.2
- 프레임워크 지원 기간을 비교해봤을 때 추후 마이그레이션 비용을 고려하여 최신 버전이 Spring Boot 3.2.4 사용했습니다.
- Spring Boot 3.0 부터는 Spring Framework 6.0 이상의 버전을 사용하고, Java 17 이상의 버전만 호환하기 때문에 Java 17을 사용했습니다.

<br>

## R2DBC
- JPA는 block I/o라 API 자체가 block이 되기 때문에, nonblocking i/o로 되는 R2DBC 사용

## JPA & QueryDsl
- 추후 확장성을 고려하였을 때 DB에 종속이지 않은 JPA로 비즈니스 로직을 구성하는게 좋다고 판단했습니다.
- JPA와 함께 QueryDsl을 사용한다면 동적 쿼리 작성과 복잡한 쿼리를 다룸에 있어서도 좋은 개발 효율을 볼 수 있다고 판단했습니다.
- JDBC vs JPQL vs Criteria vs QueryDsl
  - JDBC : 비표준, JPA 캐싱 기능 사용 불가, 쿼리 하드 코딩
  - JPQL : JPA 표준이지만 쿼리 하드코딩
  - Criteria : JPA 표준, 쿼리 하드코딩을 하지 않고 런타임 전 실수 예방을 할 수 있지만, 문법이 장황하고 복잡
  - QueryDsl : 비표준이지만 JPA 표준인 Criteria를 래핑한 라이브러리로서 Criteria를 추상화 한 직관적 인터페이스 제공

<br>

## Spring Cloud
- MSA 환경에서 클라이언트 요청을 알맞은 마이크로 서비스로 라우팅하는 API 게이트웨이 역할로서 좋다고 판단하여 사용했습니다. 
- 네트워크 레벨에서 동작하는 Ingress Controller보다 인증, 권한 부여, 데이터 변환 등을 이용할 수 있어서 사용했습니다.
- 기본 nginx controller를 사용했을 때 공통 인증 방식(토큰 인증)을 구현하기 위해서는 커스텀이 필요하다.
- 공통 인증 api 게이트웨이로서 사용하기 위해 spring cloud를 사용했습니다. 
- 현재 사용할 수 있는 기술스택으로 구현할 수 있는 방법으로 spring cloud가 적합하다고 판단하여 사용했습니다. 
- gateway는 제일 앞단에 존재하는 Ms로, 서비스가 죽으면 안되며 빠른 속도를 필요로한다. nonblocking api로 구현하기 위해 webflux를 사용했습니다. 

<br>

## H2
- H2는 메모리에서 실행될 수 있어 실행속도가 빠르다는 점을 고려하여 사용했습니다.
- 내장형 데이터베이스로, 별도의 데이터베이스 서버 설정이나 관리가 필요 없어 테스트 코드 작성 시 유용하다고 판단하여 사용했습니다.
개발 단계에서 간단하게 In-Memory DB를 사용하기 위해 도입했습니다.

<br>

## MariaDB
- 팀원들이 가장 많이 사용해보고 익숙하다는 점을 고려해서 사용했습니다.
- 무료료 사용할 수 있는 데이터베이스라는 점을 고려해서 사용했습니다.

<br>

## Redis
- 분산환경에서 인증 코드의 동기화를 위해서 외부 DB에 저장해야하는 것이 좋다고 생각했습니다.
- 이메일 인증 코드는 단기 데이터로 In-Memory DB인 Redis가 적합하다고 생각했습니다.
- 추가적으로 각 Key마다 TTL(Time To Live)을 설정하여 일정 시간 이후 무효화시킬 수 있습니다.

- 복수 Pod에서 실행되는 단일 서비스에 대한 트랙잭션을 보장위해 사용했습니다. 
- 각 마이크로 서비스의 여러 Pod에 대한 트랜잭션을 보장하기 위해 사용했습니다.

<br>

## Kafka
- 여러 마이크로 서비스들(호텔, 결제, 경매, 예약)에 걸쳐서 처리되는 트랜잭션을 원자성있게 제어하기 위해 사용했습니다.
## ㅁㄴㅇ
- 


<br>

## Elasticsearch
- 전문검색에 대한 이슈 해결하기 위함
- 경매나 예약 기능에 대해서 하나의 DB모델로 사용하면 데이터 조회 시 여러 DB에 대한 조인이 불가능하기 때문에, Read DB 서버의 역할을 하는 Elasticsearch를 사용했다.

