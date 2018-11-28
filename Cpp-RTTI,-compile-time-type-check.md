# 타입 체크

## typeid
c++의 RTTI 구현. 정확한 타입을 알아낼 수 있다.
```cpp
if(typeid(someClassCVar) == typeid(A)) {
   // someClassCVar is of class A, not a derived class
}
```
someClassCVar의 타입이 A인지 검사한다. typeid(...).name()으로 타입의 char*를 얻을 수 있음

## dynamic_cast
```cpp
if(A* test = dynamic_cast<A*>(&someClassCVar)) {
    // someClassCVar is A or publicly derived from A
}
```
someClassCVar를 A*로 캐스팅한다. 실패하면 nullptr를 리턴한다.

typeid와의 차이점은,

typeid는 해당 변수의 실제 타입을 검사하는 반면에, dynamic_cast는 A*로 캐스팅을 할 수 있기만 하면 OK다.

다시 말하면 dynamic_cast에서 someClassCVar의 타입이 A* , A를 상속받는 클래스* 둘 중 아무거나여도 성공한다는 것이다.

속도는 확실히 typeid가 빠르다.

dynamic_cast의 제대로된 활용처가 있을까 의문임

### dynamic_cast vs static_cast

downcast를 해야할 때, dynamic_cast는 느려서 static_cast를 쓴다. 물론 static_cast가 성공적으로 수행된다는 가정이 있어야 한다.
(cast를 하기 전에 대상의 실제 타입이 downcast를 할 타입인 것이 확정적이어야 한다.)
참고로 downcast에 static_cast를 쓰면 dynamic_cast를 쓰라고 권고해준다. ([cppcoreguidelines-pro-type-static-cast-downcast])

그렇다면 dynamic_cast는 왜, 얼마나 느린걸까?
우선 dynamic_cast는 C++ 의 RTTI를 이용한다. cast를 할 때 대상의 virtual table을 찾아, 실제로 캐스팅을 할 수 있는지 확인한다.
부가적인 작업이 필요하므로 그만큼 느려질텐데, 얼마나 느린지 비교를 해보자.

```cpp
// Base : TestClass
// Derived : TestClass2, TestClass2_1, TestClass2_2

const auto start = std::chrono::system_clock::now();

TestClass* testClassDerived = new TestClass2();

// dynamic_cast
for(auto i = 0; i < 1000000000; ++i)
{
    const auto casted = dynamic_cast<TestClass2*>(testClassDerived);
}

// static_cast
for(auto i = 0; i < 1000000000; ++i)
{
    const auto casted = static_cast<TestClass2*>(testClassDerived);
}

const auto elapsed = std::chrono::duration_cast<std::chrono::milliseconds>
	(std::chrono::system_clock::now() - start);

// result
dynamic_cast : 26309 msec
static_cast : 2013 msec

// 속도차이 실화?
```

dynamic_cast는 inheritance level에 따라 더 느려질 수 있다.

# Compile time template 타입 비교

## std::is_same

## std:: is_base_of, std::is_base_of_v