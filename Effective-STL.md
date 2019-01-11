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


**EP24. map::operator[]나 map::insert는 효율 문제에 주의하여 선택하자.**  
operator[]는 map에 이미 key,value가 있는 경우 overwrite하고, 없는 경우 add를 한다.
insert는 map에 key,value가 없는 경우에만 add를 한다.
원래 생성자 call(copy construction) 문제로 성능 상의 이슈가 있었으나 현재는 copy ellision과  
move semantics로 인해 차이가 없어졌다. 아무거나 쓰자.

**EP37. 범위 내의 데이터 값을 요약하거나 더하는 데에는 accumulate나 for_each를 사용하자.**

**EP39. 술어 구문은 순수 함수로 만들자.**

**EP45. count, find, binary_search, lower_bound, upper_bound, 그리고 equal_range를 제대로 파악해 두자.**

**EP50. STL 관련 웹 사이트와 친구하자.**