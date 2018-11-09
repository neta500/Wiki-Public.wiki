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


# 타입 비교

## std::is_same

## std:: is_base_of, std::is_base_of_v