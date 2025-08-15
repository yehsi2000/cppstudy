객체 슬라이싱(object slicing)이란 “파생 클래스 객체를 포인터·참조가 아닌 ‘값(value)’으로 기본 클래스 타입 변수에 복사할 때, 파생 클래스 고유의 부분이 잘려 나가고 기본 클래스 부분만 남는 현상”을 말합니다.

###  왜 발생하나?  

C++에서 값 전달(값 복사)은 대상 타입(여기서는 기본 클래스)의 크기만큼만 복사합니다. 파생 클래스는 기본 클래스에 추가 멤버(데이터·함수)를 더 갖고 있지만, 기본 클래스 변수에는 그 추가 영역이 존재하지 않으므로 잘려 나가게 되는 것이죠.

## 1. 간단한 예

```c++
#include <iostream> 
using namespace std; 

struct Base { 
	int x; 
	virtual void print() { 
		cout<<"Base x="<<x<<"\n"; 
	} 
}; 
struct Derived : Base { 
	int y; 
	void print() override { 
		cout<<"Derived x="<<x<<", y="<<y<<"\n"; 
	} 
}; 
int main(){ 
	Derived d; 
	d.x = 1; 
	d.y = 2; 
	Base b = d; // ← slicing 발생! 
	b.print(); // Base::print 호출, x=1, y 정보는 유실 }
```

위 코드에서 `Base b = d;` 할 때 `Derived`의 `y` 멤버 영역은 잘려 나가고, `b`는 단순히 `Base` 부분만 복사됩니다. 결과도 `Base::print`가 실행되고 `y`값은 사라집니다.

## 2. 슬라이싱이 일어나는 주요 경우

- 함수 인자로 기본 클래스 타입을 값으로 받을 때  
    void func(Base b) { … }  
    func(d); // 파생 부분 유실
- 함수 반환으로 기본 클래스 타입을 값으로 반환할 때
- STL 컨테이너에 `vector<Base>` 같이 값 타입으로 담을 때

## 3.  해결책·예방책

####  1. 포인터 또는 참조로 다형성 이용
- Base& r = d;
- Base* p = &d;  → 값 복사가 없으므로 파생 클래스 부분 손실이 없다.
#### 2. 스마트 포인터 or 핸들(wrapper) 사용
- vector<unique_ptr<Base\>\> vec;  
- vec.push_back(make_unique<Derived\>(…));
- vector<shared_ptr<Base\>\> 등
#### 3. 가상 복제(clone) 패턴
    
```c++
struct Base { 
	virtual ~Base() = default; 
	virtual Base* clone() const = 0; 
	virtual void print() = 0; 
};

struct Derived : Base { 
	int y; 
	Derived* clone() const override { return new Derived(*this); } 
	void print() override { … } 
}; 
… 
unique_ptr<Base> copy = unique_ptr<Base>(orig.clone());
```

→ 값 복사를 직접 제어하여 슬라이싱 없이 객체 전체를 복제

#### 4. std::variant, std::any 등 활용
- 이들 타입은 내부에 여러 타입을 저장·관리하므로 슬라이싱 문제가 없다.

## 요약

- 객체 슬라이싱은 “값 복사” 시 파생 클래스의 확장 부분이 잘려 나가는 현상
- 포인터·참조·스마트 포인터·가상 clone() 등을 써서 슬라이싱을 막자.