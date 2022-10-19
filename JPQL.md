# JPQL

## JPQL?
* jpa가 쿼리메소드 등으로 지원하지 않는 native에 가까운 객체 지향 쿼리를 짜고 싶을 때 사용한다.
* @Query 어노테이션을 사용한다.
* 즉 테이블 대상 쿼리가 아닌 엔티티를 대상으로 한다.

## 파라미터 바인딩
* 유지보수와 에러방지를 위해 위치기반이 아닌 이름기반 바인딩을 한다.
* @Param과 : 를 통해서 바인딩 한다. 아래는 예제이다.
```
@Query("select u from Users where u.name = :name")
Users findUsers(@Param("name") String name);
```

## 프로젝트에서
* 해당 프로젝트에서는 jpql을 숙지하고 프로그래밍한다.
* 주로 한 개의 필드를 업데이트하는 업데이트 문에서 사용한다.