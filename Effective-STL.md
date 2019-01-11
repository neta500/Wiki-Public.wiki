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


**EP24. map::operator[]나 map::insert는 효율 문제에 주의하여 선택하자.**  
operator[]는 map에 이미 key,value가 있는 경우 overwrite하고, 없는 경우 add를 한다.
insert는 map에 key,value가 없는 경우에만 add를 한다.
원래 생성자 call(copy construction) 문제로 성능 상의 이슈가 있었으나 현재는 copy ellision과  
move semantics로 인해 차이가 없어졌다. 아무거나 쓰자.

**EP37. 범위 내의 데이터 값을 요약하거나 더하는 데에는 accumulate나 for_each를 사용하자.**

**EP39. 술어 구문은 순수 함수로 만들자.**

**EP45. count, find, binary_search, lower_bound, upper_bound, 그리고 equal_range를 제대로 파악해 두자.**

**EP50. STL 관련 웹 사이트와 친구하자.**