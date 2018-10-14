### std::vector

1. 설명

- 메모리에 연속적으로 할당 -> Random Access 가능
- 원소를 집어넣다가 메모리 공간이 부족하면 1.5배, 2배 만큼 새로 메모리를 할당 후 복사.
- reserve : capacity를 확보함, resize : size만큼 공간을 할당하고 초기화함.(실제로 원소가 들어감. -1인가 0인가)

2. 장단점

장점
- Random Access가 가능하기 때문에 특정 위치의 원소에 접근하는게 빠름.
- Random Access가 가능하기 때문에 binary search 가능. (물론 정렬이 되어있어야 함.) -> O(1) ~ O(logn)에 탐색 가능

단점
- 연속적인 메모리 공간을 사용하기 때문에 중간에 insert, delete 연산이 느림. insert는 넣고 뒤로 밀어야되고, delete는 빼고 당겨야함.

3. 성능

insert : push_back O(1), insert(iter, value) O(n)

delete : O(n)

search : binary search - O(1) ~ O(logn)

sort : quick sort - O(nlogn) 사용 가능

### std::list
1. 설명
2. 장단점
3. 성능

### std::map
1. 설명
2. 장단점
3. 성능
### std::unordered_map
1. 설명
2. 장단점
3. 성능
### std::set
1. 설명
2. 장단점
3. 성능
### std::multi_map
1. 설명
2. 장단점
3. 성능
### std::multi_unordered_map
1. 설명
2. 장단점
3. 성능
### std::multi_set
1. 설명
2. 장단점
3. 성능
### boost::flat_map
1. 설명
2. 장단점
3. 성능
### boost::multi_index
1. 설명
2. 장단점
3. 성능