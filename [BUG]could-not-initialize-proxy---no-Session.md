
## could not initialize proxy - no Session 해결

failed to lazily initialize a collection of role: could not initialize proxy - no Session

---

### 🔹원인

ManyToOne 양방향 관계에서 inverse인 Sidedish에서 주인인 SidedishCategory를 
객체그래프탐색으로 조회할 때 영속성 컨텍스트가 종료되어 발생


> System condition

- SidedishCategory 엔티티에 Sidedish 와 연관관계에서 FetchType이 Lazy로 설정된 상황

- SidedishCategory 엔티티
```java
	@ManyToOne(fetch = FetchType.LAZY)
	@JoinColumn(name = "sidedish_id")
	private Sidedish sidedish;
```

- Sidedish 엔티티
```java
@OneToMany(mappedBy = "sidedish")
private List<SidedishCategory> sidedishCategories; 
```

### 🔹해결책
1. 다대일 inverse에 컬렉션 생성하기
```java
@OneToMany(mappedBy = "sidedish")
private List<SidedishCategory> sidedishCategories = new ArrayList<>();
```
2. @Transactional을 테스트코드에 추가하기
- [ ] 이유 적어두기 
```java
@Transactional
class SidedishRepositoryTest {

}
```

### 🔹버그코드 작성 원인

JPA강의 듣고 적용하였는데 사용법과 이유에 대해 거의 잊어버렸다는 것을 알 수 있었다.
튜토리얼 형식으로 꼭 정리해두자.


