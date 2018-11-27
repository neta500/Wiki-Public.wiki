### Static Member vs Singleton

둘다 단 하나의 객체를 만들어서 쓴다는 의미는 같다. (static은 class한정, Singleton은 전역)

namespace, Encapsulation 등과 같이 c++에서 코드의 범위를 한정짓는것은 매우 중요하기 때문에,

필요하다면 좁은 범위에서 넓은 범위로 점점 넓혀가는게 바람직하다.

그런 의미에서는 static member가 좋아 보인다.