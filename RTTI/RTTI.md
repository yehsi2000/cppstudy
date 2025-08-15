C++의 RTTI(Run-Time Type Information)는 실행 시점에 객체의 실제(동적) 타입 정보를 확인하고 안전한 형 변환을 수행하도록 돕는 메커니즘입니다. 주요 기능으로는 typeid 연산자와 dynamic_cast 연산자가 있으며, 내부적으로는 가상 함수 테이블(vtable)에 타입 정보를 실어 두는 방식으로 구현됩니다. 아래에서 개념·구현·사용법·주의사항을 정리합니다.

# 1. RTTI가 필요한 이유

- 컴파일 시점에 알 수 없는(기저 클래스 포인터나 참조로 다루는) 객체의 실제 타입을 알고자 할 때
- 안전한 다운캐스트(기저 클래스 포인터→파생 클래스 포인터)
- 다형성 기반의 유형 비교 및 처리(예: 직렬화, 디버깅, 플러그인 구조)

# 2. 전제 조건: 다형성 클래스  

- C++ RTTI는 “적어도 하나 이상의 가상 함수”를 갖는 클래스를 다형적(polymorphic)이라 보고 그에 대해서만 실행 시 타입 정보를 제공합니다.

- 클래스에 virtual 함수가 없으면 vtable이 생성되지 않고, dynamic_cast<파생*>(기저*)는 컴파일 에러(참조형의 경우 std::bad_cast를 던짐), typeid는 컴파일 시점 타입 정보만 제공합니다.

# 3. 주요 기능 및 사용법  
## 3.1. typeid 연산자

- 식(typeid(expr)) 또는 타입(typeid(T))에 대해 std::type_info 객체를 반환
- 다형 클래스 포인터/참조일 때 식이 가리키는 객체의 “실제 타입” 정보를, 아니면 “정적 타입” 정보를 반환
- 비교: `if (typeid(*basePtr) == typeid(Derived)) …`
- 주의: non-polymorphic 타입에 대해 typeid(expr)에서 expr가 포인터/참조라도 컴파일 타임 타입 정보를 준다
- type_info::name()으로 구현체별(컴파일러별) 이름 반환, 비표준(난독화된 경우도 있고 demangle 필요)

## 3.2. dynamic_cast 연산자

- 목적: 다형 클래스 포인터나 참조 간 안전한 형 변환
- 포인터 변환: 실패 시 nullptr 반환  
    예) `Derived* d = dynamic_cast<Derived*>(basePtr);`
- 참조 변환: 실패 시 std::bad_cast 예외 발생  
    예) `Derived& d = dynamic_cast<Derived&>(baseRef);`
- up-cast(파생→기저)는 static_cast로 충분하므로 RTTI 불필요, dynamic_cast도 동작
- cross-cast(공통 기저 클래스를 공유하는 타입 간 변환)도 가능
- non-polymorphic 타입에 dynamic_cast 사용 시 컴파일 에러

# 4. 내부 구현 개요

- 컴파일러는 다형 클래스마다 vtable을 생성하고, 이 테이블 어딘가에 해당 클래스의 type_info(또는 그 포인터)를 달아 둠
- dynamic_cast는 런타임에 피검사 객체의 vptr(가상 함수 테이블 포인터)을 통해 vtable로 가서 type_info 정보를 비교하거나, 상속 계층을 추적하여 변환이 안전한지 검사
- typeid은 vptr을 통해 vtable이 가리키는 type_info를 직접 참조

# 5. 장·단점  
### 장점
- 복잡한 클래스 계층에서 안전한 다운캐스트 보장
- 플러그인 구조나 직렬화에서 유연한 타입 검색 및 분기 가능  
### 단점
- 가상 함수 한 개라도 필요하므로 “순수 데이터” POD 클래스에선 불필요한 오버헤드(vptr 1개 추가, 실행 시 비교·검색 비용)
- 컴파일러마다 type_info::name() 결과가 달라 이식성 저하
- RTTI 자체를 꺼 버리면(dynamic_cast/typeid 금지) 대체 로직을 짜야 함
# 6. RTTI 비활성화

- GCC/Clang: `-fno-rtti`, MSVC: `/GR-`
- 비활성화 시 dynamic_cast(다형 타입)와 typeid(다형 타입) 모두 컴파일 에러
- 임베디드나 성능에 민감한 환경에서 RTTI 제거하고 대신 자체 식별자(enum, 태그, virtual clone 함수 등) 사용

# 7. 대안 패턴

- Visitor Pattern: 계층별 분기 처리를 visitor 인터페이스에 위임
- 내부 태그 멤버(enum 등)와 switch 문
- 자체 가상 clone/compare/serialize 함수로 동작 분기

# 8. 예제 코드

```c++
class Base { virtual ~Base() {} };  
class Derived : public Base { 
	public: void foo() {} 
};
	
void example(Base* b) {  
	// typeid  
	const std::type_info& ti = typeid(*b);  
	if (ti == typeid(Derived))  
	std::cout << "Derived 객체\n";
	
	// dynamic_cast (포인터)  
	if (auto d = dynamic_cast<Derived*>(b)) {  
		d->foo();  
	}
	
	// dynamic_cast (참조)  
	try {  
		Derived& dr = dynamic_cast<Derived&>(*b);  
		dr.foo();  
	} catch (const std::bad_cast& e) {  
		std::cout << "캐스트 실패: " << e.what() << "\n";  
	}  
}
```

요약하자면, C++ RTTI는 가상 함수로 동적 타입 정보를 확보한 뒤 typeid와 dynamic_cast를 통해 안전한 타입 비교·변환을 제공하는 메커니즘입니다. 필요성·오버헤드·이식성을 고려해 활성화 여부를 결정하고, 상황에 따라 Visitor 같은 패턴을 대안으로 활용할 수 있습니다.