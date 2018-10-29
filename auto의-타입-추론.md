brace init을 제외하면 auto의 타입 추론은 template의 타입 추론과 동일하다.
auto 내부에서 template을 만들어 타입을 추론한다.

그렇다면 실제로 auto를 사용할 때 어떻게 사용해야하는가?
auto를 사용할 때 가장 큰 관심사는 복사 생성자가 호출 되느냐, 호출되지 않느냐 일 것이다.

### auto, auto&, auto&&, auto*

```cpp
값을 리턴하는 GetValue(), 레퍼런스를 리턴하는 GetRef()

TestClass GetValue()
{
    const auto test = new TestClass();
    return *test;
}

TestClass& GetRef()
{
    const auto test = new TestClass();
    return *test;
}
```

```cpp
함수의 리턴형태에 따라 결과값을 어떻게 받아올지 생각해야한다.

auto test1 = GetRef(); // copy by value (calls copy constructor)
test1._testInt = 666; // modify value locally

auto& test2 = GetRef(); // Get by reference
test2._testInt = 777; // modify original item

const auto& test3 = GetRef(); // Get by const reference
// test3._testInt = 888; : not allowed

auto test4 = GetValue(); // copy by value (calls copy constructor)
test1._testInt = 666; // modify value locally

// auto& test5 = GetValue(); // Get by reference : not allowed
// test2._testInt = 777;

const auto& test6 = GetValue(); // Get by const reference (but calls copy constructor)
// test3._testInt = 888; : not allowed
// Value를 리턴하는 함수는 auto&로 받아도 소용이 없다.

const auto&& test7 = GetValue(); // Get by rvalue
// const auto&& test8 = GetRef(); : not allowed
// rvalue로 받아서 쓸거면 auto&&로 받는다. 당연히 Ref로 리턴한 것은 rvalue로 받을 수 없다.

auto*는 auto로 대체할 수 있다.

```

constexpr auto

auto type function

lambda auto

template auto

