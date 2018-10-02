**Reference Count**

by value - 올라감
by ref, const by ref, move - 안올라감

Reference Count의 증감은 atomic한 연산이기 때문에 증감할 때 lock을 건다.

**std::shared_ptr의 ref count 증감 매크로**
```cpp
#define _MT_INCR(x) \
	_InterlockedIncrement(reinterpret_cast<volatile long *>(&x))
#define _MT_DECR(x) \
	_InterlockedDecrement(reinterpret_cast<volatile long *>(&x))
```

lock 거는거 자체가 손해고, 멀티스레드에서 경합이 일어날 때는 더욱 손해기 때문에
Reference Count의 증감을 막기 위해 std::shared_ptr를 parameter로 넘길 때나, 복사할 때는 const ref와 move를 사용하자.
