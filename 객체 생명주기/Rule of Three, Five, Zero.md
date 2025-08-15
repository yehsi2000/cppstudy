# Rule of three
## 1. 개념

- “소멸자(Destructor)”, “복사 생성자(Copy ctor)”, “복사 대입 연산자(Copy assignment)” 중 하나를 직접 정의하면  → 나머지 둘도 반드시 직접 정의하라
## 2. 이유

- 기본 제공되는 복사 생성자·대입 연산자는 ‘얕은 복사(shallow copy)’를 수행
- 원시 포인터 멤버가 같은 메모리를 가리키게 돼 이중 해제(double free)나 메모리 누수가 발생할 수 있음

## 3. 예시

```cpp
class Buffer {  
public:  
	Buffer(size_t n) : _size(n), _data(new int[n]) {}  
	~Buffer() {
		delete[] _data; 
	}  
	
// Rule of Three: 복사 시에도 메모리를 새로 할당  

	Buffer(const Buffer& other) : 
	_size(other._size), _data(new int[other._size])  {
		std::copy(other._data, other._data+_size, _data);
	}

	Buffer& operator=(const Buffer& other) {  
		if (this == &other) return *this;  
		delete[] _data;  
		_size = other._size;  
		_data = new int[_size];  
		std::copy(other._data, other._data+_size, _data);  
		return _this;  
	}  
private:  
	size_t _size;  
	int_ _data;  
};
```


# Rule of Five (C++11 이후)
    
## 1. 개념

- C++11에서 “이동(move)” 개념이 도입됨
- 자원 소유권 이전을 위해 “이동 생성자(Move ctor)”, “이동 대입 연산자(Move assignment)”가 추가됨
- 소멸자, 복사 생성자, 복사 대입 연산자에 더해 이 두 개까지 포함 ⇒ 총 다섯 가지
- 다섯 가지 중 하나를 직접 정의하면, 나머지도 검토(필요 시 정의)하라
## 2. 이유

- 복사 대신 이동을 지원하면 불필요한 메모리 할당/해제가 줄어들어 성능 이득
- 그러나 기본 제공 이동 연산자가 없다면 컴파일러가 복사 연산자로 대체할 수도 있음

## 3. 예제

```cpp
class Buffer {  
public:  
	Buffer(size_t n) : _size(n), _data(new int[n]) {}  
	~Buffer() { delete[] _data; }  
	
	// 복사 (Rule of Three)  
	Buffer(const Buffer& other) : 
	_size(other._size), _data(new int[other._size]) {
		std::copy(other._data, other._data+_size, _data); 
	}  
	Buffer& operator=(const Buffer& other) { 
		/_…_/ 
		return *this; 
	}  
	
	// 이동 (Rule of Five)  
	Buffer(Buffer&& other) noexcept : _size(other._size), _data(other._data) { 
		other._size = 0; 
		other._data = nullptr;
	}  
	
	Buffer& operator=(Buffer&& other) noexcept {  
		if (this != &other) {  
			delete[] _data;  
			_size = other._size;  
			_data = other._data;  
			other._size = 0;
			other._data = nullptr;  
		}  
		return _this;  
	}
	
private:  
	size_t _size;  
	int_ _data;  
};
```

# Rule of Zero
    
## 1. 개념

- 가능하면 클래스 내부에서 원시 포인터·직접 할당을 사용하지 말고,  std::vector, std::unique_ptr, std::shared_ptr 같은 RAII(Resource Acquisition Is Initialization) 객체를 사용하라는 접근
- 특별 멤버 함수(소멸자·복사·이동 생성자·대입 연산자)를 한 줄도 직접 쓰지 않아도 된다
## 2. 장점

- 유지보수성·안전성↑, 예외 안전성(예: 강건한 소멸) 보장
- 개발자가 실수할 여지 감소
## 3. 예제

```cpp
#include <vector>  
class Buffer {  
public:  
	Buffer(size_t n) : _data(n) {}  
	// 멤버로 vector<int>만 있으므로  
	// 소멸자, 복사/이동 생성자·대입 연산자는 전부 컴파일러가 자동 생성  
private:  
	std::vector<int> _data;  
};
```


- Rule of Three: C++98 스타일 자원 관리 클래스
- Rule of Five: C++11 이동의미론을 고려한 확장
- Rule of Zero: 표준 라이브러리/스마트 포인터 활용으로 특별 멤버 함수를 전혀 정의하지 않음

모던 C++에서는 가능하면 Rule of Zero를 지향하고, 꼭 “직접 자원 관리”가 필요할 때에만 Rule of Five를 적용하세요. 이렇게 하면 버그 위험을 크게 줄이고, 코드 가독성과 안전성을 확보할 수 있습니다.