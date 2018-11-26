### std::variant

c++ 17에 std::variant 가 추가됬다. variant는 '형식에 안전한 공용체(union)' 이고,

개념만 보자면 'variant 클래스는 템플릿 인자 안의 클래스 중 한 가지 타입이 될 수 있다' 인데

기존에 상속을 공부할 때 많이 봤던 Animal Class를 variant로 구현해보자.

### 상속으로 구현한 기존의 Animal Class (Inheritance)

```cpp
// virtual destructor는 생략
class Animal
{
public:
    virtual void Bark() = 0;
};

class Dog : public Animal
{
public:
    void Bark() override
    {
    	std::cout << "woof-woof" << std::endl;
    }
};

class Cat : public Animal
{
public:
    void Bark() override
    {
	std::cout << "meow-meow" << std::endl;
    }
};

class Pig : public Animal
{
public:
    void Bark() override
    {
	std::cout << "oink-oink" << std::endl;
    }
};

class Farm
{
    std::vector<std::unique_ptr<Animal>> _farm;
public:
    void Bark()
    {
	for(auto& iter : _farm)
	{
	    iter->Bark();
	}
    }

    template <typename Type, typename... Args>
    void AddAnimal(Args... args)
    {
	_farm.push_back(std::make_unique<Type>(args...));
    }
};

```

### std::variant로 구현한 Animal Class
```cpp
class Dog
{
public:
    void Bark()
    {
	std::cout << "woof-woof" << std::endl;
    }
};

class Cat
{
public:
    void Bark()
    {
	std::cout << "meow-meow" << std::endl;
    }
};

class Pig
{
public:
    void Bark()
    {
	std::cout << "oink-oink" << std::endl;
    }
};

class Farm 
{
    using AnimalType = std::variant<Dog, Pig, Cat>;
    std::vector<AnimalType> _farm;
public:
    void Bark()
    {
        for(auto& iter : _farm)
	{
	    std::visit([](auto&& arg)
	    {
		arg.Bark();
	    }, iter);
	}
    }

    template <typename Type, typename... Args>
    void AddAnimal(Args... args)
    {
	_farm.push_back(Type(args...));
    }
};
```
- Inheritance는 Dynamic allocation을 해야하고, virtual table을 참조하는 비용이 있어서 

  std::variant가 훨씬 빠를거라 생각했는데 딱히 그런거도 아니다.(검색해보니 사람마다 테스트 결과랑 의견이 다름..)

- 클래스를 확장하기에는 역시 Inheritance가 용이하다.

- std::variant는 구성 요소를 참조할 때 std::visit + lambda를 써야 한다. 이거 좀 가독성이 별로다.



