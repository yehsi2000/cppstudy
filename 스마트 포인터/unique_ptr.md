
소유한 개체 또는 배열에 대한 포인터를 저장합니다. 개체/배열은 다른 `unique_ptr`이 소유하지 않습니다. 개체/배열은 `unique_ptr`이 소멸될 때 소멸됩니다.

`unique_ptr`은 리소스를 고유하게 관리
`unique_ptr` 개체는 저장하는 개체의 포인터를 저장하거나 nullptr을 저장
특정 리소스를 소유하는 `unique_ptr` 개체가 제거되면 리소스가 해제
`unique_ptr` 이동할 수 있지만 복사할 수는 없습니다

```c++ 
unique_ptr(const unique_ptr& Right) = delete; 
unique_ptr& operator=(const unique_ptr& Right) = delete;
```
복사생성자 복사대입생성자가 삭제됨


``` c++ 
std::unique_ptr<T>(new T()) //예외 발생 가능성, 안정성 측면에서 비권장
make_unique<T>(args)// 이쪽을 사용하도록 함
```

## 1. 이동 의미론과 소유권 이전

```c++
std::unique_ptr<int> a = std::make_unique<int>(10);
// std::unique_ptr<int> b = a; ❌ 컴파일 에러 (복사 불가)
std::unique_ptr<int> b = std::move(a);  // ✅ 이동 (a는 now nullptr)
```


## 2. 커스텀 Deleter

```c++
auto deleter = [](FILE* f) {
    if (f) fclose(f);
};
std::unique_ptr<FILE, decltype(deleter)> file(fopen("test.txt", "r"), deleter);
```
- `unique_ptr`의 템플릿 인자로 **삭제자 타입**을 넘기면,
- 해당 deleter는 `unique_ptr<T, Deleter>`의 **두 번째 템플릿 인자**로 들어감.
- 삭제자는 `operator()`를 구현한 함수 객체, 람다, 함수 포인터 등 가능.

## 3. unique_ptr과 배열

``` c++
std::unique_ptr<int[]> arr(new int[5]);
arr[0] = 1;
```
- `unique_ptr<T[]>`는 `delete[]`를 호출.
- 배열에서는 `operator*`, `operator->` 사용 불가.
- `std::make_unique<int[]>(size)`는 C++20부터 지원됨.

## 4. get(), release(), reset()

### `get()` – raw 포인터 접근

``` c++
std::unique_ptr<int> up = std::make_unique<int>(10);
int* raw = up.get();  // 소유권은 그대로 유지

std::cout << *raw << "\n";  // OK

delete raw;       // ❌ 절대 안 됨! (소유권은 여전히 up에게 있음)
```
- `get()`은 단지 내부 포인터를 **"임시로 관찰"하는 용도**.
- 자원은 여전히 `up`이 소유하고 있고, 나중에 `up`이 소멸되면 자동으로 `delete`됨.

### `release()` – 소유권 포기

``` c++
std::unique_ptr<int> up = std::make_unique<int>(20);
int* raw = up.release();  // 소유권을 사용자에게 넘김

std::cout << *raw << "\n";

delete raw;  // ✅ 직접 책임지고 해제해야 함!
```
- `release()`는 내부 포인터를 반환하며, 이후 `unique_ptr`은 **null 상태**가 됩니다.
- **자동 메모리 해제가 일어나지 않으므로** 사용자가 `delete`를 직접 호출해야 함.

#### get과의 주요 차이

| 항목        | `get()`             | `release()`                |
| --------- | ------------------- | -------------------------- |
| 포인터 반환    | 내부 포인터 반환           | 내부 포인터 반환                  |
| 소유권 변화    | ❌ 없음                | ✅ 소유권 포기                   |
| 포인터 해제 여부 | `unique_ptr`이 계속 관리 | 사용자가 직접 해제 필요              |
| 용도        | 임시 접근, 인자 전달        | raw pointer와 통합, 컨테이너 이동 등 |
#### 요약

| 상황                          | 사용해야 할 함수                         |
| --------------------------- | --------------------------------- |
| 단순히 내부 포인터로 뭔가 하고 싶을 때      | `get()`                           |
| `unique_ptr`가 소유권을 포기해야 할 때 | `release()`                       |
| C API에서 소유권을 스마트 포인터로 넘길 때  | `release()` + `unique_ptr`에 다시 넣기 |
| `delete`를 직접 해야 할 상황        | `release()` 사용 후 직접 `delete` 호출   |
#### c api 연동 예시
```c++
void c_function(int* out) {
    *out = 42;
}

std::unique_ptr<int> up = std::make_unique<int>();
c_function(up.get());  // ✅ get()으로 내부 포인터 전달
```

```c++
int* c_create();
void c_destroy(int*);

std::unique_ptr<int, decltype(&c_destroy)> up(c_create(), c_destroy);
```



### `reset()` – 다른 포인터로 교체하거나 메모리 해제

```c++
ptr.reset(new int(5));  // 기존 메모리 해제 후 새 포인터 소유
ptr.reset();            // 메모리 해제 후 nullptr
```
## 5. unique_ptr을 함수에 전달할 때


### 소유권을 이전하려면 → `std::move`

```c++
void somefunc(std::unique_ptr<int> p) {     // p는 소유권을 가짐 
}  

somefunc(std::move(ptr)); // ptr은 더 이상 해당 자원 소유 X
```

### 소유권 유지하고 접근만 → `T*` 또는 `const T&`

```c++
void read(const int* p) {
	std::cout << *p << "\n"; 
}  

read(ptr.get()); //raw pointer 전달
```

## 6. 게임 개발에서 활용 예

- 총알, NPC 등 수명이 명확한 게임 오브젝트에 유용.
- 배열보다 오브젝트 단위로 개별 관리할 때 적합.
- 리소스(파일 핸들, 소켓 등) 자동 해제에도 활용 가능.
- 커스텀 deleter로 파일, 리소스 등의 안전한 정리 가능.