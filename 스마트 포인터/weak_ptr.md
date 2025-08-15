
## 📌 1. `std::weak_ptr`란?

- `shared_ptr`이 소유한 자원에 대해 **참조는 하지만 소유하지 않는 포인터**입니다.
- 즉, `shared_ptr`의 **참조 카운트 증가에 관여하지 않습니다**.
- 대상 객체가 소멸되었는지 확인할 수 있으며, 필요할 때만 `shared_ptr`로 접근할 수 있습니다.

---

## 📷 비유

- `shared_ptr`은 **정식 계약자**: 자원에 대한 책임을 지고 관리함.
- `weak_ptr`은 **관찰자(observer)**: 필요할 때만 접근하며, 자원이 사라졌는지도 확인할 수 있음.

---

## ✅ 기본 예제

```c++
#include <iostream>
#include <memory>

int main() {
    std::shared_ptr<int> sp = std::make_shared<int>(42);
    std::weak_ptr<int> wp = sp;

    std::cout << "sp.use_count() = " << sp.use_count() << '\n'; // 1

    if (auto locked = wp.lock()) {
        std::cout << "Value: " << *locked << '\n'; // 42
    }

    sp.reset();  // 자원 해제

    if (auto locked = wp.lock()) {
        std::cout << "Still valid\n";
    } else {
        std::cout << "Expired!\n";  // 🔥 여기 출력됨
    }
}
```

### 핵심 함수

|함수|설명|
|---|---|
|`lock()`|유효하면 `shared_ptr`로 접근 가능, 아니면 `nullptr`|
|`expired()`|대상이 소멸됐는지 여부 확인|
|`use_count()`|참조 중인 `shared_ptr`의 카운트 확인|

---

## ⚠️ 2. 순환 참조(Circular Reference) 문제

### ❌ 잘못된 구조

```c++
struct Node {
    std::shared_ptr<Node> next;
    ~Node() { std::cout << "Node destroyed\n"; }
};

int main() {
    auto a = std::make_shared<Node>();
    auto b = std::make_shared<Node>();
    a->next = b;
    b->next = a;  // ❌ 서로 참조하면 메모리 누수
}
```

- `a`, `b` 모두 서로를 `shared_ptr`로 잡고 있어 참조 카운트가 0이 되지 않음
- 결국 소멸자 호출이 안 됨 → **메모리 누수 발생**

---

### ✅ 해결: `weak_ptr`로 하나만 관찰자 처리

```c++
struct Node {
    std::weak_ptr<Node> next;  // 🔄 소유하지 않는 참조로 변경
    ~Node() { std::cout << "Node destroyed\n"; }
};
```

- 이제 순환 참조가 끊기고, 정상적으로 소멸됨

---

## 🧠 내부 구조 이해

### `shared_ptr`은 2개의 카운트를 관리함

| 종류               | 의미                                          |
| ---------------- | ------------------------------------------- |
| **strong count** | `shared_ptr`의 개수                            |
| **weak count**   | `weak_ptr`의 개수 + 1 (`control block` 유지를 위해) |

- weak count는 shared_ptr생성시부터 1로 세팅 후 weak_ptr 생성될 때 마다 추가
- `strong count`가 0이 되면 실제 객체는 삭제되고 weak count도 1 감소
- 이 시점에서 weak_ptr이 존재한다면 weak count가 0이상이라 control block이 유지
- weak_ptr까지 모두 해제되면 weak count가 0이 되어 control block도 해제

---

## 🎯 실전 용도

|용도|예시|
|---|---|
|순환 참조 방지|트리/그래프/노드 구조|
|캐시 구현|자주 쓰는 데이터를 `weak_ptr`로만 참조|
|관찰자 패턴|옵저버가 객체 소유 안 하고 모니터링만 할 때|

---

## 📦 예시: 캐시 시스템

```c++
std::unordered_map<std::string, std::weak_ptr<Resource>> cache;

std::shared_ptr<Resource> getResource(const std::string& key) {
    auto it = cache.find(key);
    if (it != cache.end()) {
        if (auto res = it->second.lock()) {
            return res;  // 캐시에 있음
        }
    }

    // 없거나 만료됨 → 새로 생성
    auto res = std::make_shared<Resource>(key);
    cache[key] = res;
    return res;
}
```

---

## ✅ 요약 정리

| 항목        | `shared_ptr` | `weak_ptr`              |
| --------- | ------------ | ----------------------- |
| 참조 카운트 증가 | ✅            | ❌                       |
| 소유권 가짐    | ✅            | ❌                       |
| 객체 소멸 영향  | ✅            | ❌                       |
| lock() 필요 | ❌            | ✅ (접근 시 shared_ptr로 변환) |


---

## ✨ 마무리 팁

- `weak_ptr`은 **메모리를 안전하게 감시**하면서 **순환 구조를 깨는 열쇠**입니다.
- 무조건 쓴다고 좋은 건 아니며, **필요한 곳에만** 전략적으로 써야 효과적입니다.