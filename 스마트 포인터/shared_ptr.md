##  1. 기본 개념

- `shared_ptr`는 **동적 메모리(자원)**를 **여러 객체가 공유**할 수 있게 해주는 스마트 포인터.
- 참조 카운트(reference count)를 유지하면서, **마지막 소유자가 소멸할 때 delete**를 호출.
- 자원 누수 및 이중 삭제 문제를 방지.

##  2. 핵심 특징 요약

| 항목          | 설명                                          |
| ----------- | ------------------------------------------- |
| 공유 소유       | 여러 `shared_ptr`가 하나의 자원을 공동 소유              |
| 참조 카운트      | 내부적으로 소유자 수를 추적 (atomic) -> 많아지면 성능이슈 발생 가능 |
| 자동 해제       | 참조 카운트가 0이 되면 자원 삭제                         |
| 복사 가능       | 복사 생성 및 대입 가능 (카운트 증가)                      |
| 순환 참조 주의    | 서로 참조하는 구조는 메모리 누수 유발 가능                    |
| 커스텀 deleter | 생성 시 소멸자 함수를 지정할 수 있음                       |

##  3. 생성 방법

### 기본 생성

```c++
std::shared_ptr<int> sp1;  // nullptr 상태
```

### 직접 new 사용

``` c++
std::shared_ptr<int> sp2(new int(100)); //예외 취약 사용 자제
```

### make_shared (권장)

```c++
auto sp3 = std::make_shared<int>(100);
```

✅ **권장 이유**:
- 더 효율적 (포인터 + 참조 카운트를 한 번에 힙에 할당)
- 예외 안전 (자원과 관리 정보가 함께 생성되어 중간에 예외 발생해도 누수 없음)

##  4. 참조 카운트의 동작 원리

```c++
std::shared_ptr<int> a = std::make_shared<int>(42);  // count = 1
std::shared_ptr<int> b = a;                          // count = 2
{
	std::shared_ptr<int> c = a;                      // count = 3
}
// c 소멸, count = 2 
b.reset();                                           // count = 1
a.reset();                                           // count = 0, 메모리 해제!
```

- 내부적으로 `std::shared_ptr`는 **control block**을 통해 참조 카운트를 관리합니다.
- `use_count()`를 통해 현재 카운트를 확인할 수 있음.

``` c++
std::cout << a.use_count();  // 참조 카운트 출력
```

##  5. get(), reset(), use_count()

| 함수            | 설명                         |
| ------------- | -------------------------- |
| `get()`       | 내부 원시 포인터를 반환 (절대 읽기만 할것!) |
| `reset()`     | 현재 자원을 해제하거나 새 자원으로 교체     |
| `use_count()` | 참조 카운트를 반환 (디버깅용)          |

```c++
auto sp = std::make_shared<int>(10); 
int* raw = sp.get();      // 원시 포인터
sp.reset();               // 자원 해제
```

## 6. 커스텀 Deleter

``` c++
auto deleter = [](int* p) {
    std::cout << "deleted\n";
    delete p;
};

std::shared_ptr<int> sp(new int(5), deleter);
```

- 파일, 소켓, 메모리 맵 등 자원의 종류에 따라 유연하게 정리 가능.

##  7. 순환 참조(Circular Reference)의 위험

### 문제 상황:

```c++
struct Node {
    std::shared_ptr<Node> next;
    ~Node() { std::cout << "Destroyed\n"; }
};

auto a = std::make_shared<Node>();
auto b = std::make_shared<Node>();
a->next = b;
b->next = a;  // ❌ 서로 참조 → 참조 카운트 절대 0이 안 됨 → 메모리 누수
```
- `shared_ptr`끼리 서로를 참조하면 소멸자가 호출되지 않음.

### 해결 방법: `std::weak_ptr` 사용
```c++
struct Node {
    std::weak_ptr<Node> next;  // weak_ptr 사용으로 참조 카운트 증가 안 함
};
```


##  8. shared_ptr과 함수 인자 전달

### 복사 전달 (참조 카운트 증가)
```c++
void foo(std::shared_ptr<int> p);  // 카운트 증가
```
### 참조 전달 (카운트 증가 안 함, 더 효율적)
```c++
void foo(const std::shared_ptr<int>& p);  // 권장
```

##  9. 내부 구조 개요

`shared_ptr<T>`는 다음과 같은 구조를 가짐:

- T* 포인터 (자원)
- control block (ref count, weak count, deleter 등)
```c++
struct ControlBlock {
    size_t shared_count;
    size_t weak_count;
    void (*deleter)(T*);
};
```
- `make_shared`는 T 객체와 control block을 **한 번의 힙 할당**으로 생성하여 더 효율적임.

##  10. shared_ptr vs unique_ptr

| 항목      | `shared_ptr`                            | `unique_ptr` |
| ------- | --------------------------------------- | ------------ |
| 소유자 수   | 여러 개                                    | 단 하나         |
| 참조 카운트  | 있음                                      | 없음           |
| 복사      | 가능                                      | 불가           |
| 오버헤드    | control block 있음 (약간 더 무거움)             | 거의 없음        |
| 순환 참조   | 발생 가능                                   | 없음           |
| 쓰레드 안전성 | `shared_ptr`의 참조 카운트는 atomic (읽기/쓰기 안전) | 사용자가 보장해야 함  |

##  11. 게임 개발에서의 활용

- 리소스(텍스처, 애니메이션, 사운드 등)를 여러 객체에서 공유할 때 유용
- UI 위젯, 이벤트 리스너 등에서 참조를 넘기고 싶을 때 사용
- 다만 실시간 성능이 중요한 곳에서는 `shared_ptr`의 오버헤드(atomic ref count)가 문제가 될 수 있음

## 12. 자주 하는 실수

| 실수                        | 설명                                   |
| ------------------------- | ------------------------------------ |
| 순환 참조 발생                  | 반드시 `weak_ptr`과 함께 써야 해결 가능          |
| 원시 포인터 delete             | `get()`으로 얻은 포인터는 절대 `delete` 금지     |
| `make_shared` 대신 `new` 사용 | 예외 안전성과 성능 저하 가능                     |
| 공유하지 않아도 `shared_ptr` 사용  | 불필요한 오버헤드 발생 – 이럴 땐 `unique_ptr`이 적절 |

## 13. 객체 내부에서 자신을 가리키는 shared_ptr을 만들 때

```c++
class MyClass {
public:
    void doSomething() {
        std::shared_ptr<MyClass> self(this);  // ❌ 위험!
    }
};
```
- 위 코드에서 `this`를 바로 `shared_ptr`에 넘기면 **이중 소멸** 문제가 생깁니다.
- 외부에서 이미 `shared_ptr`로 관리 중인데, 또 다른 `shared_ptr`이 생기면 서로 **다른 control block**을 만들게 되고, 결국 `delete`가 두 번 호출됩니다 (undefined behavior).

### ✅ 해결: `std::enable_shared_from_this`

#### 사용 방법
```c++
class MyClass : public std::enable_shared_from_this<MyClass> {
public:
    void doSomething() {
        std::shared_ptr<MyClass> self = shared_from_this();  // 안전하게 얻음
        // 이제 self는 같은 control block을 공유함
    }
};
```
#### 전제 조건
- 반드시 외부에서 **`shared_ptr`로 생성한 객체**여야 합니다:
```c++
std::shared_ptr<MyClass> obj = std::make_shared<MyClass>();
obj->doSomething();  // ✅ OK
```

```c++
MyClass* raw = new MyClass();
raw->doSomething();  // ❌ shared_from_this() → std::bad_weak_ptr 예외 발생
```

---

### 📦 내부 동작

`enable_shared_from_this`는 내부적으로 `weak_ptr`을 하나 들고 있습니다.  
`shared_ptr`이 이 객체를 처음 소유할 때, 그 내부 `weak_ptr`을 설정해줍니다.

- `shared_from_this()`는 이 `weak_ptr`을 `lock()`해서 `shared_ptr`로 바꿔줍니다.
- 따라서 같은 control block을 공유하고, 참조 카운트가 안전하게 증가합니다.

---

### 🎯 실전 활용 예: 콜백 등록

```c++
class GameObject : public std::enable_shared_from_this<GameObject> {
public:
    void registerCallback() {
        auto self = shared_from_this();
        EventSystem::getInstance().onUpdate([self]() {
            self->update();  // 안전하게 자기 자신 접근
        });
    }

    void update() {
        std::cout << "Updating...\n";
    }
};
```

- 이렇게 하면 콜백 내에서 `this`를 직접 쓰지 않아도 안전하게 자기를 유지할 수 있습니다.

---

### ⚠️ 주의사항

|상황|문제점|
|---|---|
|`shared_from_this()` 호출 전, `shared_ptr`로 관리 안 됨|`std::bad_weak_ptr` 예외|
|상속만 해놓고 사용 안 하면|아무 효과 없음 (직접 `shared_ptr`로 생성해야 함)|
|생성자 내부에서 `shared_from_this()` 호출|❌ 아직 `shared_ptr`이 완전히 연결되지 않아서 예외 발생 가능|

---

### ✅ 요약

|항목|설명|
|---|---|
|목적|객체 내부에서 안전하게 자기 자신을 `shared_ptr`로 얻기|
|클래스 상속|`std::enable_shared_from_this<T>`|
|안전 조건|반드시 `shared_ptr`로 생성된 객체여야 함|
|내부 동작|객체가 내부적으로 `weak_ptr`을 하나 유지함|
|실전 용도|콜백, 비동기 작업, 자기 등록, 유효성 유지 등|
