- std::make_unique는 코드 안전성과 간결성을 위한 도구로 설계되었으며,
- custom deleter는 일반적인 경우보다 더 복잡한 상황에서 사용됩니다.
- 또한 custom deleter는 unique_ptr의 템플릿 파라미터에 영향을 주기 때문에 타입 추론 및 전달이 까다롭습니다.
- 그래서 make_unique는 단순화된 상황(기본 delete 사용)에만 사용하게 설계되었습니다.
```c++
std::unique_ptr<int, CustomDeleter> ptr(new int(42), CustomDeleter());
```


다만 edge case
```c++
// Foo의 생성자 인자 두 개, 그리고 커스텀 deleter 생성에 또 다른 인자가 있을 때
auto p = std::unique_ptr<Foo, Deleter>( new Foo(makeA(), makeB()), // ① Foo 객체 생성 (메모리 할당 + 생성자 호출) 
Deleter(makeC()) // ② 커스텀 deleter 객체 생성 );
```
이 코드에서 예외가 던져질 수 있는 지점은  
- makeA(), makeB() 호출 중  
- Foo 생성자 내부  
- makeC() 호출 중  
- Deleter(makeC()) 생성자 내부

새로 할당된 `Foo*`는 ①이 끝난 시점에 이미 힙에 올라가 있지만,  
②(Deleter 생성)가 실패하면 → unique_ptr 객체가 아직 만들어지지 않았으므로 → 이 포인터는 **절대** 해제되지 못하고 누수됨.

일반적으로 make함수를 사용하지 않는 경우에도 스마트 포인터 단독으로 생성하면 new 생성자에서 예외가 발생해도 알아서 delete가 발생하므로 예외에 안전하지만 함수내부 인자로 생성하면 메모리 누수가 발생할 수 있다.

```c++
void processWidget(std::shared_ptr<Widget> spw, int priority);	// 내부에서 항상 std::shared_ptr 복사본 생성

int computePriority();	// 우선 순위 계산하는 함수

processWidget(std::shared_ptr<Widget>(new Widget), computePriority());
```
이렇게 짜여진 경우 마지막 문장에서 자원 누수가 있을 수 있다.
- processWidget을 호출하기 전에 함수 인자를 먼저 평가하는데 이 인수들의 평가 순서는 정의되지 않음
- computePriority()가 new Widget 뒤에 호출되고 예외가 발생하면 new Widget객체는 유실됨


make 함수를 사용하지 못하는 상황에서 new를 사용하며 예외 안전성 문제를 겪지 않는 최선의 방책은 다른 일은 전혀 하지 않는 문장에서 new를 사용하고, 그 문장에서 smart pointer로 즉시 넘겨주는 것이다.

```c++
void cusDel(Widget *ptr);		// 커스텀 삭제자

std::shared_ptr<Widget> spw(new Widget, cusDel);
processWidget(spw, computePriority());
```
