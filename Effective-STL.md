**EP1. 적재적소에 알맞은 컨테이너를 사용하자**  
Effective STL의 존재 의의.

**EP14. reserve는 필요 없이 메모리가 재할당되는 것을 막아 준다.**  
reserve와 resize의 차이를 확실히 알자.  
reserve : vector의 capacity를 늘린다. (메모리를 미리 잡아서 reallocation을 막을 수 있다.)  
resize : 실제 원소를 resize 크기만큼 집어넣는다. (-1인가 0인가)  

각각의 함수를 수행한 후 push_back을 호출하면 어디에 원소가 삽입되는지 보면 명확하다.    
현재 크기가 5인 vector에서,  
reserve(5)를 수행 후 push_back -> 6에 원소 삽입  
resize(5)를 수행 후 push_back -> 11에 원소 삽입  

**EP23. 연관 컨테이너 대신에 정렬된 vector를 쓰는 것이 좋을 때가 있다.**  
std::map은 red-black tree로 구현되어 있어 모든 연산(search, insert, delete)이 log(n)에 수행된다.  
때문에 이 자료구조는 삽입, 삭제, 탐색이 임의대로 아무때나 이루어지는 상황에도 적절한 성능을 보여준다.  
하지만 많은 어플리케이션들이 삽입, 삭제, 탐색을 무작위로 일으키지는 않는다.  
보통 탐색이 가장 많고, 삽입과 삭제는 특수한 경우에 수행되고, 수행되는 타이밍이 정해져 있다.  
때문에 탐색하는데 걸리는 시간을 최소화하기 위한 방법을 찾았는데 이것이 sorted vector이다.  

sorted vector는 boost::flat_map으로 구현되어 있다.  
왜 sorted vector가 std::map보다 search가 빠를까? binary search는 log(n)으로  
red-black tree에서의 이진 탐색과 속도 차이가 없을텐데 말이다.  

두 가지 이유가 있다.

1. 메모리 크기 문제
tree는 트리 노드가 포인터로 연결된 구조로 되어있다. 각 노드에는 해당 노드의 왼쪽 자식과 오른쪽 자식  
노드의 포인터와 부모 노드에 대한 포인터가 기본적으로 딸려 있다. 즉 연관 컨테이너에 class 하나 저장하   
는데 최소 세 개의 포인터를 담는 메모리가 오버헤드로 걸린다는 말이다.  
반대로 vector에 저장하는 데에는 이런 오버헤드가 없다. vector는 메모리에 연속적으로 할당되기 때문이다.  

예를 들면, map에 저장하는 경우, class의 메모리 크기가 12byte라고 하면 메모리 페이지 하나(4096k)에  
약 170개의 class가 들어간다.   
4096 / 12 + 4*3 = 170.66  

vector에 저장하는 경우, 포인터 오버헤드를 제외하면 약 341개의 class가 들어갈 수 있다.  
4096 / 12 = 341.33    

사용 메모리가 많아지면 page fault가 많아질 수 있다.

2. 지역성(locality)
위에서 말한대로, vector는 메모리 공간에 연속적으로 할당되기 때문에 지역성을 잘 확보할 수 있는 상태이다.  
하지만 map은 가까운 노드 사이(부모 노드와 자식 노드)라 할 지라도 반드시 물리 메모리 위치도 가까우리라는 보장이 없다.  

이처럼 sorted vector는 map보다 search가 빠를 수 있다는 강점을 가지지만,  
vector의 특성상 삽입과 삭제, 재할당이 일어나면 답도 없기 때문에 프로그래머의 적절한 선택이 필요하다.

**EP24. map::operator[]나 map::insert는 효율 문제에 주의하여 선택하자.**  
operator[]는 map에 이미 key,value가 있는 경우 overwrite하고, 없는 경우 add를 한다.
insert는 map에 key,value가 없는 경우에만 add를 한다.
원래 생성자 call(copy construction) 문제로 성능 상의 이슈가 있었으나 현재는 copy ellision과  
move semantics로 인해 차이가 없어졌다. 아무거나 쓰자.

**EP37. 범위 내의 데이터 값을 요약하거나 더하는 데에는 accumulate나 for_each를 사용하자.**
벡터 범위 내의 값을 모두 곱한 결과를 구하기  
```cpp
const auto result = std::accumulate(vec.begin(), vec.end(), 1.0, std::multiplies<float>());
```

**EP39. 술어 구문(predicate)은 순수 함수(pure function)로 만들자.**
predicate : bool 값을 리턴하거나 내부적으로 bool로 변환될 수 있는 함수.  
보통 STL 알고리즘의 매개변수로 넘겨지는 경우가 많음.

pure function : 수행 결과가 매개변수에 의해서만 달라지는 함수.

**EP45. count, find, binary_search, lower_bound, upper_bound, 그리고 equal_range를 제대로 파악해 두자.**

**EP50. STL 관련 웹 사이트와 친구하자.**
***
