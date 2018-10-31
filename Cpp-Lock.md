## std::mutex

**1. 설명**

커널 레벨 동기화 오브젝트. 커널 레벨의 오브젝트이기 때문에 유저 레벨에서 호출할 때 system call이 발생한다.(그만큼 느리다)

하지만 다른 프로세스의 접근도 막을 수 있는 강력한 동기화 객체이다.

**2. 사용**

```cpp

std::mutex mutex;

std::scoped_lock lock(mutex);

```

**std::scoped_lock**

RAII를 고려해서 std::scoped_lock을 사용하는 것이 좋다. 기존의 std::lock_guard는 std::scoped_lock으로 완전히
대체할 수 있다.
std::scoped_lock은 std::lock_guard의 superior 버전으로, 여러개의 lock을 한번에 걸 수 있다.

```cpp
std::scoped_lock lock(mutex1, mutex2);
```

**std::shared_mutex**

std::mutex의 Read/Write 버전으로, std::shared_mutex가 있다. std::shared_mutex를 가지고
shared_lock을 걸면 Read lock, unique_lock을 걸면 R/W lock을 걸 수 있다.

```cpp
// Multiple threads/readers can read the counter's value at the same time.
unsigned int get() const 
{
    std::shared_lock<std::shared_mutex> lock(mutex);
    return value_;
}
// Only one thread/writer can increment/write the counter's value.
void increment() 
{
    std::unique_lock<std::shared_mutex> lock(mutex);
    value_++;
}
```

## CriticalSection

**1. 설명**
**2. 사용**

## RWLock

**1. 설명**
**2. 사용**

## std::atomic

**1. 설명**
**2. 사용**

## Lock free

**1. 설명**
**2. 사용**