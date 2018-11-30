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
//Then : C++ 98 code
int add(int i, int j);
int sub(int i, int j) { return i-j; }
template<class T>
T min(T a, T b) { return b<a ? b:a; }

//Now : Modern C++
auto add(int i, int j) -> int;
auto sub(int i, int j) { return i-j; }
auto min = [](auto a, auto b) { return b<a ? b:a; }

//Then : C++ 11 code
template<class T, class U>
auto add(T a, U b) -> decltype(a+b)
{
    static_assert(std::is_arithmetic<T>::value && std::is_arithmetic<U>::value);
    return a+b;
}

//Soon?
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

**THE FOLLOWING BECOMES VALID**  
나중에는 이런것이 가능해질 것이다.

```cpp
constexpr auto square(int* first, int* last){
  std::size_t N = last - first;
  int* result = new int[N]; // NEW!
  for(std::size_t i = 0; i != N; ++i, ++first){
  result[i] = *first * *first;
  }
  return result;
}

constexpr void hello() {
  int ints[] = {1,2,3,4,5};
  int* squared = square(std::begin(ints), std::end(ints));
  delete[] squared;
}
```
컴파일 타임에 new와 delete를 한다. 이 스펙은 c++ 20에 추가될 것이다.

**Make std::vector constexpr**  
std::vector에는 try-catch 구문이 포함되어있다. 그래서 try-catch를 constexpr로 만들어야 한다.
(std::vector에 원소를 emplace할 때, capacity를 다쓴 경우 reallocate를 해야하는데 새로운 컨테이너를
만들고 move할 때 try-catch가 걸려있음)  

위 이슈는 P1002에서 다루고 있다.  

```cpp
template <class T, std::size_t Size>
constexpr typename array<T, Size>::reference
array<T, Size>::at(std::size_t n) {
  if(n >= Size)
    throw std::out_of_range("array::at"); // compile error here
  return elements_[n];
}
```

아.. 컴파일 에러 훌륭해  

**FUTURE constexpr ADDITIONS**  
- std::string
- std::map and std::unordered_map
- std::optional / std::variant?
- Math functions?

**std::is_constant_evaluated()**  
P0595에서 다루고 있다. 함수 이름대로 constexpr 취급을 할지 결정할 수 있다.

```cpp
constexpr int f() {
  std::vector<int> v = {1,2,3};
  v.clear();
  return 0;
}
// std::is_constant_evaluated() true, no annotations
constexpr int X = f(); 

// std::is_constant_evaluated() false, normal runtime code
int X = f();
```
constexpr 을 결정하는 방법은 이렇게 할 수도 있다. ( P1073 : constexpr! )  
```cpp
constexpr! int square(int x) {
  return x*x;
}

constexpr int x = square(3); // OK

int y= 3;
int z = square(y); // ERROR : square(y) is not a constant expression
```

**REFLECTION IN C++**  
C#에는 reflection이란게 있어서 런타임에 타입정보, 메타데이터를 가져오는 것이 가능하다.
예를 들면 
```csharp
static void SetDefaultName(object myObject)
    {
        // Name이라는 속성이 있는지?
        PropertyInfo pi = myObject.GetType().GetProperty("Name");

        // 있으면 속성값 설정
        if (pi != null)
        {
            pi.SetValue(myObject, "Lee", null);
        }
    }
```

이런게 가능하다. c++에서는 안될까?

```cpp
struct Foo{
  int x;
  int y;
};

constexpr auto members = ???; // Foo의 멤버변수들
```

이것에 대해서는 REFLECTION TS인 N4746에서 다루고 있다.

**EXAMPLE: EXTRACTING MEMBERS**
```cpp
struct Foo {
  int x;
  long y;
};

using MetaFoo = reflexpr(Foo);
using Members = std::reflect::get_data_members_t<MetaFoo>;

using MetaX = std::reflect::get_element_t<0, Members>;
constexpr bool is_public = std::reflect::is_public_v<MetaX>;

using X = std::reflect::get_reflected_type_t<MetaX>; // x의 타입은 int
```

오..  
추가로 reflection에 대한 기능들이 있다.
- 타입 정의에 대한 source line/column 가져오기
- 멤버 타입/enum 등 가져오기
- type의 base class 가져오기
- 변수가 static인지 constexpr인지 알아내기
- base class의 property 알아내기 (virtual, public 등)

**FINAL SYNTAX NOT SETTLED YET**  
아직 결정되지 않은 최종 문법

```cpp
struct Foo {
  int x;
  long y;
}

constexpr std::reflect::Record meta_foo = reflexpr(Foo);
constexpr std::vector members = meta_foo.get_data_members();

constexpr std::reflect::RecordMember meta_x = members[0];
constexpr bool is_public = meta_x.is_public();
constexpr std::reflect::Type x = meta_x.get_reflected_type();
```

**C++20**  
- More constexpr: std::vector, std::string, std::map ..
- <experimental/reflect> (syntax TBD)

**C++23**
- Even more constexpr
- Some code injection mechanism
- <reflect> based on constexpr