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

**SOLVING THESE PROBLEMS USED TO BE A NERDY TOPIC**
- The Reflection TS: wg21.link/n4746
- Standard containers and constexpr: p0784
- Making std::vector constexpr: p1004
- Making <algorithm> constexpr: p0202
- std::is_constant_evaluated(): p0595
- constexpr! functions: p1073
- Metaclasses: p0707
- Value-based reflection: p0993
- Calling virtual functions in constexpr: p1064
- try-catch in constexpr: p1002

C++ Standards Committee Papers  
http://www.open-std.org/jtc1/sc22/wg21/docs/papers/

**SO, WHAT'S THE PLAN?**
1. Make (almost) all of C++ available in constexpr  
2. Provide a constexpr API to query the compiler
3. Provide a means for modifying the AST

**STEP 1: EXPANDING constexpr**  
중요한 자료구조 사용 및 로직 수행을 compile-time에 한다.

constexpr은 c++ 11, 14, 17을 거쳐 많은 발전을 해왔지만, 아직 한계가 있다.
- No allocations
- No try-catch
- No virtual calls
- No reinterpret_cast
이것들이 다 안된다. 특히 이것은 variable-size containers(동적 크기의 컨테이너)를 사용할 수 없다는 뜻이다.  
```cpp
template <typename Pred>
constexpr auto keep_if(const int* it, const int* last, Pred pred)
{
  std::vector<int> result;
  for(; it != last; ++it)
  {
    if(pred(*it)) result.push_back(*it);
  }
}

constexpr int ints[] = {1,2,3,4,5,6};
constexpr std::vector<int> odds = keep_if(begin(ints), end(ints), is_odd);
// 이거 안된다. vector의 allocate는 runtime에 이루어진다.
```
위 keep_if를 구현하려면, 고정길이의 std::array를 사용해야한다.  

그래서 P0784를 보면, More constexpr containers에 대한 내용이 있다.
- constexpr에 대한 새로운 표현 가능
- constexpr로 사용 가능한 std::allocator 제작
- static storage를 위한 constexpr 객체 사용


