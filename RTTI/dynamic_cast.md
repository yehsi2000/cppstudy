dynamic_cast는 C++의 RTTI 기능을 이용해 다형(Polymorphic) 클래스 계층 내에서 “안전한 형 변환(safe cast)”을 제공하는 연산자입니다. 주로 기저(Base) 클래스 포인터나 참조를 파생(Derived) 클래스 타입으로 내리꽂기(다운캐스트)하거나, 같은 계층 내에서 다른 파생 클래스 타입으로 교차 변환(cross‐cast)할 때 쓸 수 있습니다. 아래에서 요구조건·동작원리·사용법·예제·주의사항을 정리합니다.

# 1. 전제조건

- 변환 대상 타입이 반드시 다형 클래스(polymorphic class)여야 합니다.  
    즉, 해당 클래스나 기저 클래스 중 적어도 하나에 virtual 함수(보통 가상 소멸자라도 상관없음)가 있어야 vtable과 RTTI 정보가 생성됩니다.
- RTTI가 꺼져 있으면(GCC/Clang: -fno-rtti, MSVC: /GR-) 컴파일 에러가 납니다.

# 2. 문법  
- 포인터 변환:  
	- T* p2 = dynamic_cast<T*>(p1);  
- 참조 변환:  
	- T& r2 = dynamic_cast<T&>(r1);

여기서 T는 포인터 대상 타입(클래스나 인터페이스)이고, p1은 T에 대해 변환할 수 있는 기저 타입의 포인터(또는 참조)입니다.
    
# 3. 동작 원리
    

- 런타임에 p1(또는 r1)가 실제 가리키는 객체의 RTTI(type_info)를 조사
- 목표 타입 T와 계층 관계를 따져 안전 여부를 판단
- 포인터 변환: 실패 시 nullptr 반환
- 참조 변환: 실패 시 std::bad_cast 예외 발생

# 4. 지원하는 변환 종류

- Up-cast(파생→기저): static_cast로도 가능하며, dynamic_cast도 동작
- Down-cast(기저→파생): 안전 검사 후 변환
- Cross-cast(공통 기저 클래스를 공유하는 파생자 간): 공통 기저를 통해 변환
- void* 변환: 다형 클래스 포인터를 void_로, void_를 다형 클래스 포인터로도 가능

# 5. 예제

```cpp
class Base {  
	virtual ~Base() {}  
};

class A : public Base { 
	public: void a() {} 
};  
class B : public Base { 
	public: void b() {} 
};

void foo(Base* p) {  
	// 1) 다운캐스트  
	if (A* pa = dynamic_cast<A*>(p)) {  
		pa->a();  
	}  
	// 2) 참조 변환  
	try {  
		B& rb = dynamic_cast<B&>(_p);  
		rb.b();  
	} catch (std::bad_cast& e) {  
		// B 타입이 아니면 여기로  
	}  
// 3) Cross-cast: A_ -> B* (A와 B는 공통 기저 Base가 있음)  
	if (B* pb = dynamic_cast<B*>(p)) {
		/* 가능한 경우 드묾 */ 
	}  
	// 4) void_ ↔ class
	void* pv = dynamic_cast<void*>(p);  
	if (A* pa2 = dynamic_cast<A*>(pv)) { }
}
```

# 6. multiple inheritance 예시

```cpp
struct X { virtual ~X(){} };  
struct Y { virtual ~Y(){} };  
struct C : X, Y { };

X* px = new C;  
// X* → Y* 교차 변환  
Y* py = dynamic_cast<Y*>(px); // 성공, 올바른 주소 보정  
delete px;
```

# 7. 성능 오버헤드

- 변환 시 RTTI 계층 정보(type_info) 조회 및 상속 계층 탐색 비용
- 잦은 dynamic_cast는 성능 저하 유발 가능
- 대안으로 방문자 패턴(Visitor)·내부 태그(enum)·std::variant 등 고려

# 8. dynamic_cast vs static_cast

- static_cast는 컴파일 시점에만 타입 체크, 잘못된 다운캐스트도 컴파일 됨
- dynamic_cast는 런타임에 안전 검사 후 실패 처리(nullptr 또는 예외)
- 속도가 중요한 상황이거나 안전성 확보가 불필요하면 static_cast 선호

# 9. 주의사항

- 다형 클래스가 아니면 컴파일 에러
- 참조형 변환 실패는 예외로 처리하므로 try/catch 필수
- 빈번한 사용은 설계 결함 신호일 수 있음(타입 분기 대신 가상 함수 오버라이드 권장)

# 요약: 
dynamic_cast는 RTTI 기반으로 다형 클래스 계층에서 안전한 다운캐스트·교차 캐스트를 가능하게 해 주지만, 성능 비용과 설계 복잡도를 증가시킬 수 있으므로 필요할 때만 쓰고, 가상 함수 오버라이드나 다른 디자인 패턴도 함께 고려해야 합니다.