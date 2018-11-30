Herb Sutter “Thoughts on a more powerful and simpler C++ (5 of N)”  
https://www.youtube.com/watch?v=80BZxujhY38&t=2s    

Louis Dionne “Compile-time programming and reflection in C++20 and beyond”  
https://www.youtube.com/watch?v=CRDNPwXDVp0  

Heab Sutter는 세 가지 방법을 통한 c++의 simplify를 제시한다.
1. Makes user code simpler(e.g., auto, range-for)  
2. Lets us remove special cases and sharp edges  
3. Lets us discourage / deprecate problem features  

c++의 변화를 알아보자.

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

### C++은 무엇인가? "C++같은" 은 무엇인가?

*Core principles:*

1. Zero-overhead absraction  
Major current trend : ↓dynamic, ↑static  
_concepts, contracts, constexpr, static error types_  
_virtual -> templates, RTTI -> reflection, ..._  
2. Determinism & control
3. Link compatibility  

### 왜 컴파일 타임 프로그래밍을 고려해야 하는가?

**CONSTANT INITIALIZATION**  
아래처럼 array 초기화를 compile-time에 하고, run-time에 사용할 수 있다.
```cpp
// Lookup table for e^i with i in [0, 1000]
constexpr std::array<double, 1001> exps = compute_exp(0, 1000);

int main() {
    int i = read_From_user();
    std::cout << exps[i] << '\n';
    return 0;
}
```

**BOILERPLATE REDUCTION**  
(BOILERPLATE 는 보일러판, 빨래판이라는 뜻)  

```cpp
enum class Color { RED, GREEN, BLUE, YELLOW, PURPLE };

std::ostream& operator<<(std::ostream& out, Color, color){
  switch(color){
    case Color::RED:     out << "RED"; break;
    case Color::GREEN:   out << "GREEN"; break;
    case Color::BLUE:    out << "BLUE"; break;
    case Color::YELLOW:  out << "YELLOW"; break;
    case Color::PURPLE : out << "PURPLE "; break;
  }
  return out;
}

int main() {
  Color color = read_from_user();
  std::cout << color << '\n';
  return 0;
}
```
c++에는 뭔가 작은 일을 지겹게 반복해야하는 코드를 작성해야할 때가 있다.  
위 코드같은 패턴은 여러분의 코드에 하나쯤은 있을 것이다. 직접 작성했던 매크로로 생성했던간에. 짜증난다.  
compile-time programming은 빨래판처럼 거지같은 코드를 줄일 수 있다.  

SOLVING THESE PROBLEMS USED TO BE A NERDY TOPIC

