### const reference vs std::move

좀 오래된 얘기지만 c++ 11에 move semantics가 추가되었고, const ref보다

Pass by value and std::move가 속도 면에서 빠르다는 이야기가 많다.

왜 빠른지, 진짜 빠른지 알아보자.

reference : https://web.archive.org/web/20140205194657/http://cpp-next.com/archive/2009/08/want-speed-pass-by-value/
reference : http://ozt88.tistory.com/47?category=118910 (Modern effective c++)

### Wand Speed? Pass by Value.

### move가 항상 좋다는 편견은 버려.