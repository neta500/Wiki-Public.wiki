**Exception Safety in cpp**

https://msdn.microsoft.com/en-us/library/hh279653.aspx?f=255&MSPPError=-2147217396

**Errors and Exception Handling (Modern C++)**

https://msdn.microsoft.com/en-us/library/hh279678.aspx?f=255&MSPPError=-2147217396

### No-fail Guarantee

### Strong Exception Guarantee

### Basic Exception Guarantee

### RAII (Resource Acquisition is Initialization)

직역하면 리소스의 획득은 초기화이다. 인데 무슨 말이냐하면 자원 관리는 객체의 생명과 연결되어있다는 것이다.
자원의 획득은 객체가 생성될 때(특히 초기화 과정에서), 자원의 회수는 객체가 소멸될 때(특히 스코프를 벗어날 때)
한다는 c++의 idiom이다.

예를 들면,

```cpp
void UnsafeFunction()
{
    Resource* resource = new Resource();

    /* Do something with resource */

    thisFunctionCanThrowException();

    /* Do something else with resource */

    delete resource;
}
```

위 함수는 exception safe 하지 않다. heap memory(자원)를 할당해 놓았는데, 해제하는 코드가 실행되기 전에
예외가 발생하면, 자원이 제대로 해제되지 않는다. 즉 이것은 memory leak의 원인이 된다.

```cpp
void UnMaintainableFunction() 
{
    Resource* resource = nullptr;
    try 
    {
        resource = new Resource();
  
        /* Do something with resource */
  
        thisFunctionCanThrowException();

        /* Do something else with resource */

        delete resource;
    }
    catch(std::exception& e) 
    {
        delete resource;
        throw e;
    }
}
```

위 코드는 예외가 발생하면 예외를 잡아서 자원의 해제를 해준다. 하지만 보기에 좋지 않고, 유지보수도 힘들어 보인다.
그래서...

```cpp
void SafeFunction() 
{
    auto resource = std::make_unique<Resource>();

    /* Do something with resource */

    thisFunctionCanThrowException();

    /* Do something else with resource */
}
```

스마트 포인터를 이용해서 객체를 생성했다. 스마트 포인터는 포인터의 생명주기가 다하면 자동으로 할당된
객체를 해제해주기 때문에 memory leak을 유발하지 않고, 코드도 깔끔하다.

### noexcept

### stack unwinding