### std::variant

c++ 17에 std::variant 가 추가됬다. variant는 '형식에 안전한 공용체(union)' 이고,

개념만 보자면 'variant 클래스는 템플릿 인자 안의 클래스 중 한 가지 타입이 될 수 있다' 인데

예를 들면, 기존에 상속을 공부할 때 대표적으로 쓰였던 Animal Class를 variant로 구현해보자.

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
