Herb Sutter “Thoughts on a more powerful and simpler C++ (5 of N)”  
https://www.youtube.com/watch?v=80BZxujhY38&t=2s    

Louis Dionne “Compile-time programming and reflection in C++20 and beyond”  
https://www.youtube.com/watch?v=CRDNPwXDVp0  


**Herb Sutter “Thoughts on a more powerful and simpler C++ (5 of N)”**  

Heab Sutter는 세 가지 방법을 통한 c++의 simplify를 제시한다.
1. Makes user code simpler(e.g., auto, range-for)  
2. Lets us remove special cases and sharp edges  
3. Lets us discourage / deprecate problem features  

그동안 c++의 변화를 알아보자.

```cpp
Then : C++ 98 code
int add(int i, int j);
int sub(int i, int j) { return i-j; }
template<class T>
T min(T a, T b) { return b<a ? b:a; }

Now : Modern C++
auto add(int i, int j) -> int;
auto sub(int i, int j) { return i-j; }
auto min = [](auto a, auto b) { return b<a ? b:a; }

Then : C++ 11 code
template<class T, class U>
auto add(T a, U b) -> decltype(a+b)
{
    static_assert(std::is_arithmetic<T>::value && std::is_arithmetic<U>::value);
    return a+b;
}

Soon?
auto add(Number auto a, Number auto b) { return a+b; }
```