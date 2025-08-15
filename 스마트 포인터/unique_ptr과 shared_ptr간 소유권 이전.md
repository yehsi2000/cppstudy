## 🔄 `unique_ptr → shared_ptr`로 이전

### ✅ 왜 필요한가?

- `unique_ptr`는 소유권이 단 하나일 때 사용합니다.
- 그런데 나중에 해당 객체를 **여러 곳에서 공유**하고 싶을 수도 있죠.
- 이럴 땐 `unique_ptr`에서 `shared_ptr`로 **한 번만** 소유권을 넘기면 됩니다.

---

## ✅ 방법 1: `std::move`로 직접 이전

``` c++
std::unique_ptr<MyClass> uptr = std::make_unique<MyClass>();

// 소유권 이전
std::shared_ptr<MyClass> sptr = std::move(uptr);
```

### ✔️ 동작 원리

- `shared_ptr` 생성자에 `unique_ptr`을 **이동(move)** 시키면,
- `shared_ptr`가 새로운 control block을 만들고, 자원을 소유하게 됩니다.
- 이후 `uptr`은 null 상태가 되고, 자원은 `sptr`이 관리합니다.

---

## ⚠️ 잘못된 예 (복사하려고 할 경우)

```c++
std::shared_ptr<MyClass> sptr = uptr;  // ❌ unique_ptr는 복사 불가
```

- 컴파일 에러 발생
- `unique_ptr`는 복사가 금지되어 있기 때문에 반드시 `std::move` 해야 함

---

## 📦 예제 전체 코드

```c++
#include <memory>
#include <iostream>

struct MyClass {
    MyClass() { std::cout << "Constructed\n"; }
    ~MyClass() { std::cout << "Destructed\n"; }
};

int main() {
    std::unique_ptr<MyClass> uptr = std::make_unique<MyClass>();

    std::shared_ptr<MyClass> sptr = std::move(uptr);

    std::cout << "uptr is " << (uptr ? "not null" : "null") << "\n";
    std::cout << "sptr use count = " << sptr.use_count() << "\n";
}
```

### 출력 결과:
```
Constructed
uptr is null
sptr use count = 1
Destructed
```

---

## ✅ 실전 팁

### 1. `unique_ptr`로 먼저 자원을 만든 다음, 공유가 필요해졌을 때 `shared_ptr`로 넘기는 것이 성능상 더 좋을 수 있습니다.

```c++
auto up = std::make_unique<MyClass>();
// ... 단독 사용
auto sp = std::shared_ptr<MyClass>(std::move(up));
```

### 2. `make_shared`로 처음부터 만드는 경우에는 **control block + 객체를 한 번에 할당**해서 성능이 더 좋습니다. 따라서 **처음부터 shared가 필요하면 make_shared를 쓰는 게 더 낫습니다.**

---

## ⛔ 반대로 `shared_ptr → unique_ptr`은 불가능!

- 이유: `shared_ptr`는 공유된 소유권을 가지므로, `unique_ptr`처럼 **단독 소유로 되돌릴 수 없습니다.**
    
- 만약 억지로 하려면 `use_count()`가 1일 때만 `get()`으로 포인터를 받아서 `shared_ptr`을 `reset()`하고 `unique_ptr`에 넣는 식인데, **매우 위험하고 비권장 방식**입니다.

---

## ✅ 결론 요약

|상황|권장 방법|
|---|---|
|`unique_ptr` → `shared_ptr`|`std::shared_ptr<T>(std::move(uptr))`|
|`shared_ptr` → `unique_ptr`|❌ 안전한 방법 없음 (비권장)|
|공유가 처음부터 필요하다면|`std::make_shared<T>()` 사용|
|처음엔 단독 사용, 나중에 공유|`unique_ptr`로 만들고 `shared_ptr`로 이전|