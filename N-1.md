# N+1

- JPQL 사용시, 즉시로딩, 지연로딩 상관없이 연관관계 객체의 탐색이 이뤄질때 N번의 쿼리가 발생하는 상황
- 현 프로젝트에서는 카테고리에 해당하는 반찬목록을 가져올 때 조인과 categoryId의 조건절이 필요하여 JPQL을 사용하였고
해당 sidedish.getCategories()의 속성을 가져올 때 발생

## 일반적인 해결방법
- fech join 사용
- 배치 사이즈 사용
- 엔티티그래프 라는 애노테이션 사용

## 실행 SQL 보기 
 [콘솔을 통해 실행 SQL 확인하기](https://github.com/mybloom/PROJECT_JPA_sidedish/wiki/executedSqlViaConsole)

## 일반 join
- JPQL로 조인 쿼리로 작성한 한방 쿼리이다. 그러나 select에서 가져오는 컬럼이 해당 객체(Sidedish)로 한정되어 있다.(이건 지연로딩으로 셋팅해서 그런 것이라 추측한다.) 
- 그래서 연관관계 객체를 탐색할 때 다시 N번의 쿼리가 발생한다.


## fetch join 

- fetch join으로 N+1 쿼리는 해결이 되었다. 
- 일반 조인 일 때,  select해서 가져오는 컬럼이 해당 객체인 sidedish로 한정되어 있었다.
- 반면 fetch join은 select로 가져오는 컬럼이 연관 객체인 sidedishCategory도 포함되어 있고 자동으로 해당 객체에 바인딩도 된다.
- 하지만 fetch join 은 JPA가 제공하는 paging 객체를 사용하지 못한다고 했다. 


