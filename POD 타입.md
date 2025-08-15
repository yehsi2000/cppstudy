# 1. trivial 타입

- “컴파일러가 자동으로 만들어 주는(암묵적) 생성·복사·이동 생성자, 대입 연산자, 소멸자”만을 갖고,
- 사용자가 직접 작성한(user-provided) 생성자·소멸자·대입 연산자나 가상 함수·가상 기반 클래스가 없으며,
- 모든 (직접) 멤버와 기저(base) 클래스 역시 trivial(비(非)트리비얼 요소가 없어야 함)일 때  
    → 그 타입을 trivial 이라고 부릅니다.

## 주요 조건

- default constructor가 암묵적(implicitly-declared)이고 user-provided 가 아님
- copy/move 생성자와 대입 연산자가 암묵적이고 모두 trivial
- 소멸자(destructor)가 암묵적이고 trivial
- 가상 함수나 virtual base class가 없어야 함
- 모든 직접 멤버와 기저 클래스 역시 trivial

예)
- 스칼라 타입(int, double, 포인터 등)
- POD(또는 trivial) 타입만으로 이루어진 배열
- 사용자 정의 구조체라도
```cpp
struct S { int x; double y; };
```
- 처럼 특별히 생성자·소멸자·가상 기능을 정의하지 않았다면 trivial

# 2. standard-layout 타입

- 멤버와 기저 클래스 선언 순서가 일정 조건(모든 non-static data member가 같은 접근 제어(public/private/protected) 레벨, 가상 함수·가상 상속 금지, 첫 멤버가 POD 타입 등)을 만족할 때  
    → standard-layout 이라고 부릅니다.


# 3. POD 타입

- C++11 이전의 “Plain Old Data” 개념을 계승하며, C++11부터는  
    POD = trivial && standard-layout  
    를 만족하는 타입을 가리킵니다.
- 즉, 메모리를 `memcpy` 등으로 통째로 복사해도 안전하고, C 언어의 struct 와 ABI 호환이 보장됩니다.

# 4. 정리

- trivial 타입: “전부 컴파일러가 만들어 주는(암묵적인) 생성자·소멸자만 쓰고, 가상이나 사용자 정의가 전혀 없는” 타입
- POD 타입: trivial + standard-layout 조건을 함께 만족하는, C 호환 가능한 “구조체 같은” 타입

이들 타입은 초기화·소멸 오버헤드가 없고, 이진 호환성이 좋아 low-level 프로그래밍이나 바이트 단위 I/O, C API와의 연동 등에 자주 쓰입니다.