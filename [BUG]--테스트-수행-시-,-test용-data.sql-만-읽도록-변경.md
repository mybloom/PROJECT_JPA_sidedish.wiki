Bug History

> 에러, 버그
  -  `원인` 
  -  `해결책` 
  -  `버그를 왜 빠르게 찾지 못했는지 기록`

---

## 테스트 수행 시 , test용 data.sql 만 읽도록 수정

test용 data.sql 만 읽어야 하는데 main/resources 의 data.sql도 읽었던 상황

---

### 🔹문제 원인

> system condition
- DB : H2 
- TEST DB : 메모리 DB사용  , jdbc:h2:mem:jpasidedish_test
- test/resources에 application.xml , data.sql 을 설정


> 문제 원인
- main/resources 의 data.sql을 먼저 수행 후  test/resources 의 data.sql 수행   
 PK 값도 insert되도록 쿼리문을 작성하여 뒤에 수행되는 data.sql에서 `primary key violation` 에러 발생
- 문제는 main/resources 의 data.sql 는 수행되면 안되는 것이다.

### 🔹 해결책 
1. 실행한 테스트코드 클래스 위에 아래 애노테이션을 붙여준다.   
`@TestPropertySource(properties = { "spring.config.location=classpath:application-testrun.yml" })`

2. application-testrun.yml 에 관련 data.sql 의  위치를 지정해준다.    
spring:  
  sql:
    init:
      mode: always
      data-locations: classpath:data-test.sql


> 테스크 코드 전체 코드 
```
@TestPropertySource(properties = { "spring.config.location=classpath:application-testrun.yml" })
@SpringBootTest
class CategoryRepositoryTest {

	private static final Logger log = LoggerFactory.getLogger(CategoryRepositoryTest.class);

	@Autowired
	CategoryRepository categoryRepository;

    // * setUp() 메서드는 실행되었으나 data-test.sql은 실행되지 않았다.
/*	@BeforeEach
	@Sql({"classpath:data-test.sql"})
	void setUp() {
		log.debug("***실행됨");
	}*/


	@Test
	@DisplayName("최상위 카테고리가 가지고 있는 서브 카테고리 목록 조회")
	@Transactional
	void selectCategoryList() {
		//given

		//when
		List<Category> categoryList = categoryRepository.findAll();

		//then
		assertThat(categoryList).hasSize(6)
			.anyMatch(category -> category.getParent().getTitle().contains("_테스트"));

		//삭제 할 부분
		for (Category category : categoryList) {
			System.out.println(category.toString());
		}

	}
}
```

### 🔹에러/버그를 왜 빠르게 찾지 못했는지 
- 에러의 원인은 에러 메세지에 나와 있어 빨리 찾았으니 해결 방법을 찾는 것이 오래 걸렸다. 
- 설정 파일 관련해서는 `매뉴얼`을 파악하고 있어야 한다고 생각한다. 그러나 공식문서 매뉴얼을 봐도 사용 예시가 없으면 따라하기 어려울 수 있다.
- 그래서 구글링을 통해 관련 셋팅을 따라 해봐도 되지 않아 ,  검색어를 달리 하면서 찾고 적용하느라 늦어졌다.
- [ ] application.properties/yml 설정 속성들을 정리해둬야겠다. 



### 🔹참고자료
- application.properties : https://100100e.tistory.com/389
- 테스트코드에서 script로 데이터 생성방법 : https://jellybeanz.medium.com/spring-boot-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%BD%94%EB%93%9C%EC%97%90%EC%84%9C-sql-script-%EB%A1%9C-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%83%9D%EC%84%B1-%EB%B0%A9%EB%B2%95-spring-boot-test-data-initialize-by-sql-script-810a00c05019
- 테스트코드 용 yml 설정파일 적용 방법 : https://stay-hungry.tistory.com/17
- 루이,쿠킴 지난 프로젝트 설정 파일 