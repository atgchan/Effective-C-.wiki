#항목 32: public 상속 모형은 반드시 "is-a"를 따르도록 만들자

* public 상속은 기본 클래스 객체가 가진 "모든 것들"이 파생 클래스 객체에도 그대로 적용된다고 단정하는 상속이다.
* 모든 파생 클래스 객체는 기본 클래스 객체의 일종이다.


#항목 33: 상속된 이름을 숨기는 일은 피하자

* C++의 이름 가리기 규칙은 '이름'을 가려 버린다. 타입이 다르냐 같냐는 신경쓰지 않는다.
* 기본 클래스와 파생 클래스에 있는 이름이 같은 함수들이 받아들이는 매개변수 타입이 다르건 말건 상관 없다.
* 가상 함수인지 비가상 함수인지의 여부에도 상관없이 이름이 가려진다.
* 그 이유는 어떤 라이브러리/프레임워크를 이용하여 파생 클래스 하나를 만들 때 멀리 떨어져 있는 기본 클래스로부터 오버로드 버전을 상속시키는 경우를 막겠다는 것이다.

### 가려진 이름은 using 선언을 써서 끄집어낼 수 있다.

기본 클래스로부터 상속을 받는데 오버로드된 함수가 그 클래스에 들어있고 이 함수들 중 몇 개만 재정의 하고 싶다면 각 이름에 대해 using 선언을 붙여 주어야 한다. 이렇게 하지 않으면 이름이 가려지고, 가려진 이름은 상속받을 수 없다.


# 항목 34: 인터페이스 상속과 구현 상속의 차이를 제대로 파악하고 구별하자

* 순수 가상 함수를 선언하는 목적은 파생 클래스에게 함수의 인터페이스만을 물려주려는 것.
    * 사실은 순수가상 함수에도 정의를 제공할 수 있다. 단, 반드시 클래스 이름을 한정자로 붙여주어야 한다.
* 단순 가상 함수를 선언하는 목적은 파생 클래스로 하여금 함수의 인터페이스뿐만 아니라 그 함수의 기본 구현도 물려받게 하자는 것.
    * 따로 구현을 해도 되고 궂이 필요 없으면 기본 제공되는 형태를 사용하라는 뜻.

### 단순 가상 함수의 위험성

* 이 기본 동작을 원한다고 명시적으로 밝히지 않았는데도 이 동작을 물려받는데 걸림돌이 없다.
* 파생 클래스에서 요구하지 않으면 주지 않는 방법을 사용.
    * 순수 가상함수로 정의하고, 밑에 defaultFly 같이 기본 구현을 담당하는 protected 비가상 함수를 따로 만든다.
    * 파생 클래스에서는 fly(){ defaultFly(); } 같은 식으로 순수가상함수를 재정의해서 사용한다.
    * 순수 가상 함수가 재정의 될 수 있다는 성질을 이용해 새로운 이름을 만드는 대신 순수 가상 함수와 가상 함수를 따로 부모에서 정의하고 파생 클래스의 재정이 부분에서 부모Class::fly() 를 호출해서 사용할 수 도 있다.

### 비가상 함수

* 멤버함수가 비가상 함수로 되어있다는 것은, 이 함수는 파생 클래스에서 다른 행동이 일어날 것으로 가정하지 않았다는 뜻.

### 클래스 설계시 많이 발견되는 결정적인 실수

* 모든 멤버 함수를 비가상 함수로 선언하는 것. 특히 비가상 소멸자가 문제가 될 수 있다.
* 80-20의 법칙. 어지간 한 프로그램에서는 전체 실행 시간의 80%가 소모되는 부분이 전체 코드의 20%밖에 되지 않는다.
* 모든 멤버 함수를 가상 함수로 선언하는 것. 

# 항목 35: 가상 함수 대신 쓸 것들도 생각해 두는 자세를 시시때때로 길러 두자

### 가상 함수는 반드시 private 멤버로 두어야 한다고 생각하는 사람들이 있다.
* 이 때 사용하는 방법이 non-virtual interface (NVI) 라고 알려져 있는 Template method의 C++버전 구현이다.
````c++
class GameCharacter {
public:
  int healthValue() const // 파생 클래스는 이 함수를 재정의 할 수 없다.
  {
    ... // 사전 동작 수행
    int retVal = doHealthValue(); // 실제 동작 수행 부분
    ... // 사후 동작 수행
    return retVal;
  }
  ...
private:
  virtual int doHealthValue() const // 파생 클래스는 이 함수를 재정의 할 수 있다.
  {
    ...
  }
};
````
* 위 NVI 관용구의 이점은 가상 함수가 호출되기 전 어떤 상태를 구성하고 호출된 후 그 상태를 없애는 작업이 랩퍼를 통해 공간적으로 보장이 된다는 것.
* 뮤텍스 잠금을 건다든지, 로그를 만든다든지, 클래스의 불변속성과 함수의 사전조건이 만족되었나를 검증하는 작업 등이 '사전' 동작에 들어갈 수 있다.
* '사후' 동작으로는 뮤텍스 잠금을 푼다든지, 함수의 사후조건을 점검하고 클래스의 불변속성을 재검증하는 작업 등을 할 수 있다.
* 즉 파생 클래스는 함수를 재정의 할 수 있지만, 그 동작이 수행될 시점을 지정하는 것은 기본 클래스의 고유 권한이 된다.

### 함수 포인터로 구현한 전략 패턴
* 위의 예제에서 캐릭터의 체력치를 계산하는 부분이 궂이 캐릭터의 일부일 필요가 없다.
* 각 캐릭터의 생성자에 체력치 계산용 함수의 포인터를 넘기게 만들고 이 함수를 호출해서 계산을 수행할 수 도 있다.
````c++
class GameCharacter; // 전방 선언

int defaultHealthCalc(const GameCharacter& gc); //체력치 계산에 대한 기본 알고리즘을 구현한 함수

class GameCharacter {
public:
  typedef int (*HealthCalcFunc)(const GameCharacter&);

  explicit GameCharacter(HealthCalcFunc hcf = defaultHealthCalc)
  : healthFunc(hcf)
  {}

  int healthValue() const
  { return healthFunc(*this); }
  ...
private:
  HealthCalcFunc healthFunc;
};
````
* 위와 같은 설계는 몇 가지 재미있는 융통성을 가지고 있다.
    + 같은 캐릭터 타입으로부터 만들어진 객체들도 체력치 계산 함수를 각각 다르게 가질 수 있다.
    + 게임이 실행되는 도중에 캐릭터에 대한 체력치 계산 함수를 바꿀 수 있다.
* 하지만 단점도 있는 법!
    + 체력치 계산 함수가 GameCharacter 클래스 계통의 멤버 함수가 아니라는 점은, 체력치가 계산되는 대상 객체의 비공개 데이터는 이 함수로 접근 할 수 없다는 뜻도 된다.
    + public 영역에 없는 부분을 비멤버 함수도 접근할 수 있게 하려면 그 클래스의 캡슐화를 약화시키는 방법밖에는 없다는 것이 일반적인 법칙이다. 이러한 trade off는 설계를 보면서 스스로 판단해랏.

### tr1::function으로 구현한 전략 패턴
* 위 계열의 객체는 함수호출성 개체(callable entity)를 가질 수 있고, 이들 개체는 주어진 시점에서 예상되는 시그니처와 호환되는 시그니처를 가지고 있다.
````c++
class GameCharacter;
int defaultHealthCalc(const GameCharacter& gc);

class GameCharacter {
public:
  //HealthCalcFunc는 함수호출성 개체로서, GameCharacter와 호환되는 어떤 것이는 넘겨 받아서 호출될 수 있으며 
  //int와 호환되는 모든 타입의 객체를 반환한다.
  typedef std::tr1::function<int (const GameCharacter&)> HealthCalcFunc;

  explicit GameCharacter(HealthCalcFunc hcf = defaultHealthCalc)
  : healthFunc(hcf)
  {}

  int healthValue() const
  { return healthFunc(*this); }
  ...
private:
  HealthCalcFunc healthFunc;
};
````
* HealthCalcFunc 타입은 일반화된 함수 포인터 타입처럼 동작한다.
* tr1::function을 인스턴스화 하기 위해 매개변수로 쓰인 '대상 시그니처'를 보면 'const GameCharacter'에 대한 참조자를 받고 int를 반환하는 함수이다.
* 이렇게 정의된 function타입으로 만들어진 객체는 앞으로 대상 시그니처와 호환되는 함수호출성 개체를 어떤 것도 가질 수 있다.
* 여기서 '호환된다'라는 말은 함수호출성 개체의 매개변수 타입이 const GameCharacter& 이거나 const GameCharacter& 으로 암시적 변환이 가능한 타입이며, 반환 타입도 암시적으로 int로 변환될 수 있다는 뜻.
* 위 와의 차이점은 GameCharacter가 이제는 좀 더 일반화된 함수 포인터를 물게 된다는 것이다.
* 하지만 이로 인해 생긴 융통성은 대단하다!
````c++
short calcHealth(const GameCharacter&); // 체력치 계산 함수. 반환부가 int가 아닌것에 주목!

struct HealthCalculator { // 체력치 계산용 함수 객체를 만들기 위한 클래스.
  int operator()(const GameCharacter&) const
  { ... }
};

class GameLevel {
public:
  float health(const GameCharacter&) const; // 체력치 계산에 쓰일 멤버함수. 반환 타입이 int가 아니다.
  ...
};

class EvilBadGuy: public GameCharacter {
  ...
};

class EyeCandyCharacter: public GameCharacter {
  ...
};

EveilBadGuy ebg1(calcHealth); // 체력치 계산용 함수를 사용.

EyeCandyCharacter eccl(HealthCalculator()); // 체력치 계산용 함수 객체를 사용.

GameLevel currentLevel;
...
EvilBadGuy ebg2( // 체력치 계산을 위한 멤버 함수를 사용하는 캐릭터.
  std::tr1::bind(&Gamelevel::health, currentLevel, _1)
);
````
* 위의 bind 정의문은, ebg2의 체력치를 계산하기 위해 GameLevel 클래스의 health 멤버 함수를 써야 한다는 것이다.
* 현재 GameLevel::health 함수는 매개 변수 하나를 받는 것으로 선언되어 있지만 실제로는 2개를 받는다.
* GameLevel 객체 하나를 암시적으로 받아들이기 때문.
* 이 객체는 this 포인터가 가르키는 것이다.
* 하지만 GameCharacter 객체에 쓰는 체력치 계산 함수가 받는 매개변수는 하나이다.
* 만약 ebg2의 체력치 계산에 GameLevel::health 함수를 쓰려고 한다면 매개변수 두 개를 받는 함수를 매개변수 한 개만 받는 함수로 바꿔야 한다.
* 따라서 우리는 위의 예제에서 GameLevel::health 함수가 호출될 때 마다 currentLevel이 사용되도록 묶어준 것이다.
* ebg2의 체력치 계산 함수는 항상 currentLevel 만을 GameLevel 객체로 쓴다고 지정한 것.
* _1은 ebg2에 대해 currentLevel과 묶인 GameLevel::health 함수를 호출할 때 넘기는 첫 번째 자리의 매개변수를 뜻한다.
    + 숫자 형태의 토큰은 tr1::bind로 묶인 함수를 호출할 때 대체할 자유 매개변수 리스트에 대한 자리채움자이다.

### 고전적인 전략 패턴
* 체력치 계산 함수를 나타내는 클래스 계통을 아예 따로 만들고, 실제 체력치 계산 함수는 이 클래스 계통의 가상 멤버 함수로 만드는 것.
````c++
class GameCharacter;

class HealthCalcFunc {
public:
  ...
  virtual int calc(const GameCharacter& gc) const
  { ... }
  ...
};

HealthCalcFunc defaultHealthCalc;

class GameCharacter {
public:
  explicit GameCharacter(HealthCalcFunc *phcf = &defaultHealthCalc)
  : pHealthCalc(phcf)
  {}

  int healthValue() const
  { return pHealthCalc->calc(*this); }
  ...
private:
  HealthCalcFunc *pHealthCalc;
};
````
* '표준적인' 전략 패턴 구현 방법에 친숙한 경우 빨리 이해할 수 있다.
* HealthCalcFunc 클래스 계통에 파생 클래스를 추가함으로써 기존의 체력치 계산 알고리즘을 조정/개조 할 수 있는 가능성을 열어놓았다.

### 이번 항목 요약
* 어떤 문제를 해결하기 위한 설계를 찾을 때 가상 함수를 대신하는 방법들도 고려해 보자.
    + 비가상 인터페이스 관용구를 사용한다. (NVI) : NVI는 그 자체로 템플릿 메서드 패턴의 한 예이다.
    + 가상 함수를 함수 포인터 데이터 멤버로 대체한다. 단점은 그 클래스의 public 멤버가 아닌 것들은 접근할 수 없다.
    + 가상 함수를 tr1::function 데이터 멤버로 대체한다. 일반화된 함수 포인터처럼 동작하나 주어진 대상 시그니처와 호환되는 모든 함수호출성 개체를 지원한다.
    + 한쪽 클래스 계통에 속해 있는 가상 함수를 다른 쪽 계통에 속해 있는 가상 함수로 대체한다.


# 항목 36: 상속받은 비가상 함수를 파생 클래스에서 재정의하는 것은 절대 금물!
* 클래스 B를 상속받은 클래스 D에서 D->mf();를 호출할 때 D에서 mf()가 재정의 되어있다면 형변환 시 B의 함수가 불리나 변환하지 않으면 D의 함수가 불린다.
* 이렇게 동작하는 이유는 B::mf 및 D::mf 등의 비가상 함수는 정적 바인딩으로 묶이기 때문이다.
    + 바인딩이란 프로그램 소스에 쓰인 각종 내부 요소, 이름, 식별자들에 대해 값 혹은 속성을 확정하는 과정을 일컫는다.
    + 이 과정이 빌드 중에 이루어 지면 정적 바인딩이라 하고, 실행 중에 이루어지면 동적 바인딩이라고 한다.
    + C++의 가상 함수의 바인딩은 문서상으로는 동적 바인딩으로 되어 있으나, 구현상으로는 런타임 성능을 높이기 위해 정적 바인딩을 쓰고 있다.
    + 즉, 컴파일 중에 아예 가상 함수 테이블을 파생 클래스에 맞게 바꿈으로써 걷보기에는 파생 클래스 타입에서 오버라이드한 가상 함수를 호출하는 것처럼 보이게 만드는 것이다.
* 반면 가상 함수의 경우엔 동적 바인딩으로 묶인다.
* 만약 mf 함수가 가상 함수였다면, mf가 pB에서 호출되든 pD에서 호출되든 D::mf가 호출된다.


# 항목 37: 어떤 함수에 대해서도 상속받은 기본 매개변수 값은 절대로 재정의하지 말자
* 가상 함수는 동적으로 바인딩되지만, 기본 매개변수 값은 정적으로 바인딩 된다.
* 객체의 정적 타입은 프로그램 소스 안에 우리가 써놓은 선언문을 통해 그 객체가 갖는 타입이다.
````c++
class Shape {
public:
  enum ShapeColor { Red, Green, Blue };

  // 모든 도형은 자기 자신을 그리는 함수를 제공해야 한다.
  virtual void draw(ShapeColor color = Red) const = 0;
  ...
};

class Rectangle: public Shape {
public:
  virtual void draw(ShapeColor color = Green) const; // 기본 매개변수 값이 달라졌다.
  ...
};

class Circle: public Shape {
public:
  virtual void draw(ShapeColor color) const;
  ...
}
````
* Shape *pc = new Circle; 의 경우 각각의 정적 타입은 모두 Shape* 이다.
* 하지만 이들이 진짜로 가르키는 대상이 달라지지는 않는다.
* 객체의 동적 타입은 현재 그 객체가 진짜로 무엇이냐에 따라 결정되는 타입이다.
* pc의 동적 타입은 Circle* 이 된다.
* 동적 타입은 대개 프로그램이 실행되는 도중 대입문을 통해 바뀐다.
* 그리고 가상 함수는 동적으로 바인딩 된다. 호출이 일어난 객체의 동적 타입에 따라 어떤 함수가 호출될지 결정된다.
* 하지만 가상 함수는 동적으로 바인딩 되어있지만 기본 매개변수는 정적으로 바인딩되어 있다.
* 즉 파생클래스에 정의된 가상함수를 호출하면서 기본 클래스에 정의된 기본 매개변수 값을 사용해버릴 수 있게 된다.
    + 만약 함수의 기본 매개변수가 동적으로 바인딩된다면, 프로그램 실행 중에 가상 함수의 기본 매개변수 값을 결정할 방법을 컴파일러쪽에서 마련해야 한다.
    + 지금의 매커니즘은 속도 유지와 구현 간편성에 무게를 더 두어 내린 결정의 결과.

````c++
class Shape {
public:
  enum ShapeColor { Red, Green, Blue };
  
  virtual void draw(ShapeColor color = Red) const = 0;
  ...
};

class Rectangle: public Shape {
public:
  virtual void draw(ShapeColor color = Red) const;
  ...
};
````
* 그렇다고 위와 같은 코드는 중복성 + 의존성으로 매우 안좋다.
* 다른 방법으로 눈을 돌려보는 것이 현명한 방법이다.
* 비가상 인터페이스 NVI 관용구를 사용하자.
````c++
class Shape {
public:
  enum ShapeColor { Red, Green, Blue };
  
  void draw(ShapeColor color = Red) const
  {
    doDraw(color);
  }

private:
  virtual void doDraw(ShapeColor color) const = 0; //진짜 작업이 이루어짐
  ...
};

class Rectangle: public Shape {
public:
  virtual void doDraw(ShapeColor color) const; //기본 매개변수 값이 없다.
  ...
};
````
* 비가상 함수는 파생 클래스에서 오버라이드되면 안 되기 때문에 위와 같이 설계하면 draw 함수의 color 매개변수에 대한 기본값을 깔끔하게 Red로 고정시킬 수 있다.



#항목 38: has-a 혹은 is-implemented-in-terms-of 를 모형화할 때는 객체 합성을 사용하자

* 합성이란 어떤 타입의 객체들이 그와 다른 타입의 객체들을 포함하고 있을 경우에 성립하는 그 타입들 사이의 관계를 일컫는다.
* 예를 들면 간단한 Set을 구성하기 위해서 Set : list 를 상속받으면 Set = list가 되는데, 이는 동일한 값이 중복해서 들어갈 수 없는 Set을 표현하는데 부적절하게 된다.
* 따라서 위의 경우에서는 Set이라는 클래스 안에 list를 has-a관계로 두어 구현하는 것이 더 적합하다.
* 응용 영역에서 객체 합성의 의미는 has-a이다. 구현 영역에서는 is-implemented-in-terms-of의 의미를 갖는다.


#항목 39: private 상속은 심사숙고해서 구사하자

* private으로 상속하면 일어나는 첫번 째 동작 규칙은 컴파일러는 일반적으로 파생 클래스 객체를 기본 클래스 객체로 변환하지 않는다.
* 그 다음 동작 규칙은 클래스로부터 물려받은 멤버는 파생 클래스에서 모조리 private 멤버가 된다.
* private 상속의 의미는 is-implemented-in-terms-of 이다.
* 상속의 의미는 부모 클래스에서 쓸 수 있는 기능들 몇 개를 활용할 목적으로 한 행동이지 클래스간에 어떤 개념적 관계가 있어서 한 것이 아니다. 

### 할 수 있으면 객체 합성을 하고 꼭 해야하는 경우에만 private 상속을 하자
* 비공개 멤버를 접근할 때 혹은 가상 함수를 재정의할 경우
* 하지만 꼭 private 상속을 해야 하는가..
````c++
class Widget {
private:
  class WidgetTimer: public Timer {
  public: 
    virtual void onTick() const;
    ...
  };

  WidgetTimer timer;
};
````
* 위와 같이 사용하면 Widget 클래스가 Timer를 private 상속받지 않고도 원하는대로 구현을 할 수 있다.
* 클래스 내 클래스 정의... 이래도 되는건가 싶지만..

### 현실적으로 private 상속보다 객체 합성 조합이 더 많이 쓰이는 이유
* Widget 클래스를 설계하는데 있어서 파생은 가능하게 하되, 파생 클래스에서 onTick을 재정의 할 수 없도록 설계차원에서 막고싶을 때
* Widget의 컴파일 의존성을 최소화 할 수 있다. Timer에 관련된 어떤 요소도 #include 할 필요가 없기 때문!



#항목 40: 다중 상속은 심사숙고해서 사용하자
* 다중 상속의 첫번 째 사실. 둘 이상의 기본 클래스로부터 똑같은 이름을 물려받을 수 있게 된다.
* 심지어 하나는 private이고 하나는 public 이어도 c++ 컴파일러는 접근 가능성을 확인하기 전에 호출에 대해 최적으로 일치하는 함수인지를 먼저 확인한다. 
* 다중 상속은 단일 상속보다 복잡하고 모호성 문제를 안고 있다. 
* 가상 상속을 사용하게 되면 크기 비용, 속도 비용이 늘어나며 초기화 및 대입 연산의 복잡도가 커진다. 따라서 궂이 사용하려면 가상 기본 클래스에는 데이터를 두지 않는 것이 현명하다.
