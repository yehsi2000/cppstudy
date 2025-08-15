## ❌ 원시 포인터를 `delete`하면 발생하는 문제

### 예시 코드:

```c++
auto sp = std::make_shared<int>(100);
int* raw = sp.get();

delete raw;  // ❌ 매우 위험한 행위!
```

---
## 🔥 1. **이중 해제(Double Free)**

- `shared_ptr`는 참조 카운트가 0이 되면 **자동으로 delete를 호출**합니다.
    
- 하지만 당신이 먼저 `delete raw;`를 호출하면, 이후 `shared_ptr`가 또 `delete`를 호출하면서 **같은 메모리를 두 번 해제**하려고 합니다.
    

➡️ 이로 인해 **프로그램이 크래시**나 **UB(정의되지 않은 동작, undefined behavior)** 발생.

---

## ⚠️ 2. **이상한 버그 / 크래시 / 침묵하는 메모리 손상**

이중 해제는 즉각적으로 터질 수도 있지만, 다음과 같은 증상으로 이어질 수 있습니다:

| 문제                 | 설명                              |
| ------------------ | ------------------------------- |
| segmentation fault | 메모리에 접근하려다 충돌                   |
| heap corruption    | 메모리 관리자가 이상한 상태가 됨              |
| use-after-free     | 이미 해제된 메모리를 사용                  |
| random crash       | 증상이 즉시 안 나타날 수도 있음 (매우 디버깅 어려움) |

---

## 💡 왜 `get()`이 위험한가?

`get()`은 단순히 내부 포인터를 **"보기만" 하는 용도**입니다.  
즉, `shared_ptr`이 메모리를 **소유**하고 있다는 사실은 변하지 않으며, **사용자는 해제를 해서는 안 됩니다.**

```c++
auto sp = std::make_shared<MyClass>();
MyClass* raw = sp.get();

// raw를 사용할 수는 있지만:
raw->doSomething();

//delete raw; ❌ 절대 금지!
```

---

## ✅ 언제는 괜찮은가?

다음과 같이 **사용은 가능**하지만, 해제는 절대 하면 안 됩니다:

- 원시 포인터를 함수 인자로 넘길 때
    
- 디버깅/로깅/간단한 연산을 할 때
    
```c++
void doSomething(MyClass* ptr) {
    ptr->print();
}

auto sp = std::make_shared<MyClass>();
doSomething(sp.get());  // ✅ OK
```

## 📌 정리

| 행위                 | 안전한가? | 설명                    |
| ------------------ | ----- | --------------------- |
| `sp.get()`로 포인터 얻기 | ✅     | 보기만 가능, 해제는 안 됨       |
| `delete sp.get()`  | ❌     | 메모리를 이중 해제할 위험        |
| `free(sp.get())`   | ❌     | C의 메모리 해제 방식 사용 금지    |
| `sp.reset()`       | ✅     | 소유한 자원을 해제 (참조 수 줄이기) |
