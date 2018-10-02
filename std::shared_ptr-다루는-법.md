### **Reference Count**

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

### **Multi Thread with shared_ptr**

shared_ptr의 Reference Count 증감연산은 위에서 보는 것처럼 스레드 안전하다.

하지만 shared_ptr 자체는 멀티 스레드로부터 보호받지 못한다.

다시말해 shared_ptr가 가리키는 객체는 동시에 못바꾸더라도, shared_ptr라는 포인터 자체를 여러 스레드에서 동시에 바꾸려고 하면
망한다는 소리다.

```cpp
std::shared_ptr<int> g_ptr;

void thread1()
{
	while(true)
	{
		std::shared_ptr<int> temp;
		temp = g_ptr;
		if (1 != *temp) std::cout << "error" << '\n';
	}
}

int main()
{
	g_ptr = std::make_shared<int>(1);
	std::thread th{ thread1 };

	while(true)
	{
		auto local_ptr = std::make_shared<int>(1);
		g_ptr = local_ptr;
	}

	return 0;
}
```

메인스레드와 thread1에서 g_ptr를 서로 바꾸려고 들고 있다. 이러면 조진다.
결과는 error, crash

```cpp
std::shared_ptr<int> g_ptr;

void thread1()
{
	while(true)
	{
		std::shared_ptr<int> temp;
		temp = std::atomic_load(&g_ptr);
		if (1 != *temp) std::cout << "error" << '\n';
	}
}

int main()
{
	g_ptr = std::make_shared<int>(1);
	std::thread th{ thread1 };

	while(true)
	{
		auto local_ptr = std::make_shared<int>(1);
		std::atomic_exchange(&g_ptr, local_ptr);
	}

	return 0;
}
```

atomic 연산을 쓰면 괜찮음.
std::atomic_shared_ptr는 c++20에 나온다.