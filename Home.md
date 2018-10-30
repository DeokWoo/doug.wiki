LENDIT CODING CONVENTION
======================== 
 
INTRO
------------------------
프로그래밍 언어는 한글, 영어, 일본어 등과 흡사하다. 한글에도 지역마다 사투리가 존재하고 그 지역에서 원활한 소통을 하려면 그 지역의 사투리를 잘 배우고 사용해야 한다.  
이는 프로그래밍 세계에서도 마찬가지이다. 코딩 스타일에서 표준이라는 것은 존재하지 않지만, 동일한 회사 내에서, 최소한 동일한 팀 내부에서는 같은 코딩 스타일을 결정하고 관리하고 유지하는 것이 원활한 소통과 작업 효율을 증가시키는 길이 될 것이다.

기본적으로 아래와 같은 사항을 지키며 작업을 하고, 작업을 마친 후엔 꼭 **reformat code(단축키 : command + alt + L)을 통해 간격, 공백등의 컨벤션을 맞춘다.**  
IDE 렌딧 컨벤션 설정은 위키에서 확인하여 설정한다. (<https://lendit.atlassian.net/wiki/spaces/DEV/pages/15237121>)

레거시 코드들은 지켜지지 않은 부분이 많지만, 리팩토링과 새로 작업하는 코드는 최대한 컨벤션을 지키며 작업한다.  
이 문서는 누구나 수정이나 추가할 수 있고, 끊임없이 좋은 설계와 코드를 위해 활발한 토론을 거쳐 문서가 업데이트 되는 것을 지향하고 있다.

#### **_여기서 가장 중요한 점은 어떤 코딩 컨벤션을 선택하느냐가 중요한 것이 아니라, 통일된 기준으로 코드를 작성하는 것이 중요하다._**  

Naming
------------------------
1. 기본적으로 네이밍은 누구나 알 수 있는 쉬운 단어를 선택한다.
	- 쓸데없이 어려운 고급 어휘를 피한다.

1. 변수는 **CamelCase**를 기본으로 한다.
	- loanApp, loanContract, statusCode 등...

1. 데이터베이스 필드명과 ENUM은 단어 사이를 **snake_case**를 사용하여 구별한다.
	- status_cd, cust_email, STATUS_NORMAL 등...

1. URL, 파일명 등은 **kebab-case**를 사용한다.
	- market-trade, user-pdf-file, payment-history 등...

1. 패키지명은 단어가 달라지더라도 **무조건 소문자**를 사용한다.
	- frontend, loanapp, customtags 등...

1. ENUM이나 상수는 대문자로 네이밍한다. 이때, 변수명은 최대한 의미있는 것으로 네이밍한다.
	- STATUS_NORMAL, STATUS_CANCEL *(O)* / STATUS_TYPE_01, STATUS_TYPE_02 *(X)*

1. 함수명은 소문자로 시작하고 **동사**로 네이밍한다.
	- getUserId(), isNormal() 등...

1. 클래스명은 **명사**로 작성하고 UpperCamelCase로 작성한다.
	- LoanMasterService.class, LoanAppController.kt 등...

1. 객체 이름을 함수 이름에 중복해서 넣지 않는다. (= 상위 이름을 하위 이름에 중복시키지 않는다.)
	- line.getLength() (O) / line.getLineLength() (X)
	- loanMaster.statusCd (O) / loanMaster.masterStatusCd (X)

1. 컬렉션은 복수형을 사용하거나 컬렉션을 명시해준다.
	- List<Int> Ids, Map<User, Int> userMap 등...

1. **이중적인 의미를 가지는 단어는 지양한다.**
	- event, design 등...

1. 의도가 드러난다면 되도록 짧은 이름을 선택한다.
	- retreivePaymentDate() (X) / getPayDate() (O)
	- **단, 축양형을 선택하는 경우는 개발자의 의도가 명백히 전달되는 경우이다. 명백히 전달이 안된다면 축양형보다 서술형이 더 좋다
.**  

1. LocalDateTime -> xxxAt, LocalDate -> xxxDt 로 네이밍한다.  

1. 객체를 조회하는 함수는 JPA Repository에서 findXxx 형식의 네이밍 쿼리메소드를 사용하므로 Service단에서는 혼란을 피하기 위해 함수 네
이밍은 getXxx으로 한다.  


Structure
------------------------
> 설계에 대한 고민은 항상하기 마련이다. 좋은 설계를 위해 꾸준히 고민하고 리팩토링하고 작업하는 것을 지향한다.


1. Service Interface를 만든다.
	- Service - ServiceImpl 구조를 사용한다.

1. **패키지는 목적별로 묶는다.**
	- coupon(쿠폰 관련 패키지), market(렌딧마켓 관련 패키지) 등...
	- **단, 목적별 패키지로 묶었을 시 클래스가 너무 많아진다면, 다시 목적별로 소분류하거나 목적이 같을 시에는 기능별(api, service, repository)로 패키지를 묶을 수 있다.
	- 가장 상위 패키지가 목적별로 나눠져있는 것이 중요하다.

1. Controller에서는 최대한 Service에서 어떤 작업을 수행할지 호출하는 역할과 Exception처리 만을 담당한다.
	- Controller단에서 로직을 구현하는 것을 지양한다.
	- Controller에서 많은 서비스 메소드를 호출하는 것과 로직을 구현하는 것은 다르다. (= Controller가 무조건 코드가 짧아야한다는 >뜻이 아니다.)

1. 하나의 메소드와 클래스는 하나의 목적을 두게 만든다.
	- 하나의 메소드 안에서 한가지 일만 해야한다.
	- 하나의 클래스 안에서는 같은 목적을 둔 코드들의 집합이여야 한다.

1. 메소드와 클래스는 최대한 작게 만든다.
	- 메소드와 클래스가 커진다면 하나의 클래스나 메소드가 동시에 여러 동작을 하고 있을 확률이 크다.
	- **수많은 책임을 떠안은 클래스를 피한다. 큰 클래스 몇 개가 아니라 작은 클래스 여럿으로 이뤄진 시스템이 더욱 바람직하다.**
	- 클래스를 나누는 것을 두려워 하지 말자

1. 도메인 서비스가 만들어지는 것을 피한다.
	- 도메인 Member가 있을 때, MemberService가 만들어지는 것을 피한다.
	- 도메인 서비스가 만들어지면 자연스레 수많은 책임을 떠안은 큰 클래스가 생긴다.
	- 도메인 Member가 있을 때, MemberService가 만들어지는 것을 피한다.
	- 도메인 서비스가 만들어지면 자연스레 수많은 책임을 떠안은 큰 클래스가 생긴다.
	- 기능별로 세분화하는 것을 우선적으로 생각한다.



Programming
---------------------------  
1. 반복되는 코드를 작성하지 않는다.

1. 변수는 최대한 사용하는 위치에 가깝게 선언한다.

1. 파라미터 변수와 내부 변수를 구별할 땐 언더바가 아닌 this로 구별한다.
	- this.name = name (O) / name = _name (X)

1. 오버라이딩된 함수는 `@Override`를 필수로 기입한다.

1. 코드의 길이가 짧고 명료한 것도 좋지만, 가독성이 현저히 떨어진다면 코드를 좀 더 풀어쓴다.
	- 특히, 코틀린의 경우 유용한 메소드로 인해 코드의 길이를 현저히 줄일 수 있지만, 3자 입장에서 봤을 때 어느정도 가독성이 있는지 다시 한번 확인하는 작업을 하자.

1. 모든 예외는 무시하지말고 처리한다. 만약 예외를 처리하지 않을거라면 그 이유에 대해서 명확하게 주석을 던진다.

1. 예외를 던질 때는 최대한 세부적인 Exception(= Custom Exception)을 던진다.

1. 조건이 복잡한 경우 임시 boolean을 변수로 만들어 단순화한다.
	```
	val isNormal = (count == 10) && (age >= 20) && (weight < 100)

	if (isNormal) {
	...
	}
	```

1. 최대한 정상적인 경우를 if 조건문에 넣고 예외를 else에 둔다.
	- if (statusCd == NORMAL) (O) / if (statusCd != NORMAL) (X)

1. 내부 트랜잭션 메소드를 호출하지 않는다.
	- 같은 클래스 내에서 `@Transactional`로 설정되어 있는 메소드를 호출하면 트랜잭션이 적용되지 않는다.

1. 최대한 객체 타입 대신 기본 자료형을 사용하고, 생각지도 못한 자동 객체화가 발생하지 않도록 유의한다.

1. 목적에 맞는 HTTP메소드를 사용한다.
	- 단순히 데이터 조회 목적이라면 GET방식을 사용하고, 데이터 삽입/수정 목적이라면 POST방식을 사용한다.




Database
-----------------------------
1. 테이블을 생성할 때, 테이블 코멘트를 달아준다.
	- loan_master_uid int(11) NOT NULL COMMENT '유저에게 보여지는 채권번호'

1. boolean은 타입을 tinyint(1)가 아닌 boolean을 사용한다

1. 관련있는 테이블끼리는 통일된 prefix를 붙인다.
	- trade_setting, trade_item, trade_fee ....

1. postfix에 aud가 붙으면`@Audited` 어노테이션을 사용하여 변경 내역을 저장한 테이블이고 postfix에 history가 붙으면 따로 관리하는 내역
의 테이블이다.



Kotlin
----------------------------
1. 관련있는 DTO들은 한 파일에 작성한다.

1. 파라미터가 적은 클래스는 한 줄로 작성하지만, 파라미터가 많아질 경우 파라미터 들여쓰기를 통일시킨다.

	```
	class Person(id: Int, name: String)
	```
	```
	class Person(
		id: Int,
		name: String,
		age: Int,
		weight: Double
	) : Human
	```

1. 문자열 템플릿을 활용한다.
	- val str = "name" + user.name (X) / val str = "name ${user.name}" (O)



Java
----------------------------
1. 날짜 타입은 String이 아닌 LocalDate를 사용한다.



Vue
----------------------------



JPA
----------------------------
1. 쿼리메소드로 표현할 수 있는 건 최대한 쿼리메소드로 사용한다.
	- findByTypeCdAndRev 등...
	- 쿼리메소드로 표현할 수 없다면 JPQL, JPQL로도 표현할 수 없다면 native query를 사용한다.
	- 하지만, 특수한 경우에는 JPQL을 사용할 수 있다. (즉시 호출 등...)
	- 이미 mysql과 종속되어 있지만... 최대한 DB와의 종속을 피해보자.

1. 반복문 안에서 save하는 것이라면 List로 한번에 save 하는 방법을 생각한다.
	- for { noteRepository.save() } (X) / for { noteList.add(note) } noteRepository.save(noteList) (O)



JPA Entity
----------------------------
1. Entity Data Class에서 EntityWithUpdatedTime()을 상속받아 create_at과 updated_at을 자동으로 추가한다.
	- Entity에 따로 property를 작성하지 않아도 된다.

1. `@Table` 어노테이션과 `@Column`어노테이션에 name옵션을 사용하여 명시적으로 테이블과 매핑시킨다.
	- @Table(name = "loan_app") / @Column(name = "user_id")

1. DDL 생성을 hibernate에 의존하지 않기 때문에 `@Column` 어노테이션의 nullable, length옵션은 실질적으로 의미가 없으므로 사용하지 않는
다.

1. 현재 사용하지 않는 property는 삭제하고(이후 DB에서도 안전하게 삭제), 당장 삭제가 어려울 경우 `@Deprecated("설명")`을 붙인다.

1. `@Transient` 사용은 지양한다. 정말 목적이 임시일 때만 사용한다.

1. Kotlin으로 Entity Class를 작성할 경우 다음의 규칙들을 따른다. ([참조](https://lendit.atlassian.net/wiki/spaces/DEV/pages/241860642/Kotlin))
	1. data class로 작성한다.
	1. property에는 최대한 default값을 넣어준다.
		- Int = 0 / String = "" / nullable한 경우 null
	1. nullable하지 않은 String의 경우, ""로 초기화된 값이 DB에 저장되기 전에 의미있는 값으로 채워졌는지 확인하기 위해 @field:NotBlank 어노테이션을 붙인다.
	1. nullable하지 않은 enum 타입이나 LocalDateTime 타입 등은 null로 초기화하고@field:NotNull 어노테이션을 붙여서 확인한다.
		- org.jetbrains.annotations.NotNull을 쓰지 않도록 주의한다.
	1. Boolean -> isXxx, Boolean? -> xxx로 property를 naming한다.



주석
----------------------------
1. 주석은 설명하려는 구문에 맞춰 들여쓰기한다.

1. 한줄 주석은 // 로 처리하고 여러줄은 /* */ 로 처리한다.

1. 주석은 레거시를 유발시킬 수 있으므로, 코드가 변경되면 주석도 변경해주는 것을 잊지말자

1. 주석은 나쁜 코드를 보완하지 못한다. 그러므로 코드로 의도를 표현한다.

1. 메소드 설명은 javadoc(/* */)형식으로 service단에 작성한다.



Lendit
----------------------------
1. 현재 작업하는 branch에서 submodule도 수정을 했다면 반드시 **master에 머지하기 직전**에 submodule을 먼저 submodule master에 머지하>고 작업하는 branch가 submodule master를 보도록 커밋한 후에 branch를 master에 머지한다.

1. 마스터에서 직접 commit하는 것을 금지한다.

1. 사용하지 않는 코드는 삭제한다.
	- migration, 과거 케이스들의 로직을 삭제한다.

1. 여러 프로젝트에서 공통으로 사용되는 코드는 common에서 작업한다.
