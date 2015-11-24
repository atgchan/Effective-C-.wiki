# 항목 18 : 인터페이스 설계는 제대로 쓰기엔 쉽게, 엉터리로 쓰기엔 어렵게 하자

### 사용자가 저지를만한 실수의 종류를 머리에 넣어두고 있어야 한다.
*새로운 타입을 들여와 인터페이스를 강화한다.
````c++
struct Day {
  explicit Day(int d)
  : val(d) {}
  int val;
};
struct Month {
  explicit Month(int m)
  : val(m) {}
  int val;
};
struct Year {
  explicit Year(int y)
  : val(y) {}
  int val;
};
class Date {
public:
  //Date(int month, int day, int year);
  Date(const Month&m, const Day& d, const Year& y);
  ...
}

Date d(Month(3), Day(30), Year(1995));
````
    * 추가로 월의 개수는 12개 뿐이므로 Month 타입은 static Month Jan() {return Month(1);} 이런 식으로 미리 함수를 지정해놓을 수 있다.

* 일관성을 유지하라.
    * 함수명, 반환 타입 등
        * stl에서 size(), begin() 등 명칭을 통일하면 하나만 알면 다 알 수 있게 인터페이스를 맞춘다.
    * tr1::shared_ptr을 사용하면 사용자가 무심코 저지를 수 있는 실수 몇 가지를 쉽게 없앨 수 있다.


# 항목 19: 클래스 설계는 타입 설계와 똑같이 취급하자
### 점검항목..
* 새로 정의한 타입의 객체 생성 및 소멸은 어떻게 이루어져야 하는가?
* 객체 초기화는 객체 대입과 어떻게 달라야 하는가?
* 새로운 타입으로 만든 객체가 값에 의해 전달되는 경우에 어떤 의미를 줄 것인가?
* 새로운 타입이 가질 수 있는 적법한 값에 대한 제약은 무엇으로 잡을 것인가?
* 기존의 클래스 상속 계통망(inheritance graph)에 맞출 것인가?
* 어떤 종류의 타입 변환을 허용할 것인가?
* 어떤 연산자와 함수를 두어야 의미가 있을까?
* 표준 함수들 중 어떤 것을 허용하지 말 것인가?
* 새로운 타입의 멤버에 대한 접근권한을 어느 쪽에 줄 것인가?
* 선언되지 않은 인터페이스로 무엇을 둘 것인가?
* 새로 만드는 타입이 얼마나 일반적인가?
* 정말로 꼭 필요한 타입인가?


# 항목 20: '값에 의한 전달'보다는 '상수객체 참조자에 의한 전달' 방식을 택하는 편이 대게 낫다
* 불필요한 복사가 일어나지 않는다.
* 복사손실 문제가 없어진다.
* 기본제공 타입 및 STL 반복자, 함수 객체 타입에는 맞지 않는다.

````c++
class Window {
public:
  ...
  std::string name() const;
  virtual void display() const;
};

class WindowWithScrollBars: public Window {
public:
  ...
  virtual void display() const;
};

void printNameAndDisplay(Window w) //매개변수가 Window이기때문에 함수를 호출하며 상속받은 WindowWithScrollBars를 넘겨주면 값이 잘려나간다.  
{
  std::cout << w.name();
  w.display();
}

void printNameAndDisplay(const Window &w) { ... }// 이렇게 하면 잘려나가지 않는다.

WindowWithScrollBars wwsb;
printNameAndDisplay(wwsb);
````

# 항목 21: 함수에서 객체를 반환해야 할 경우에 참조자를 반환하려고 들지 말자

# 항목 22: 데이터 멤버가 선언될 곳은 private 영역임을 명심하자

### public 이면 안되는 이유
* 문법적 일관성에 위배된다.
    * 멤버에 접근할때 항상 함수를 사용하는것이 일반적이고 이를 따르는것이 좋다.
* 데이터 멤버의 접근성에 대해 훨씬 정교한 제어를 할 수 있다.
* Encapsulation  
    * 현재의 구현을 나중에 바꾸기로 결정할 수 있는 권한을 예약하는 셈.
    * 클래스의 불변속성이 항상 유지된다.

### protected도 마찬가지이다
* 파악조차 힘들만큼 많이 사용되고 있을 수 있다.
* 한번 public 혹은 protected로 선언하고 사용자가 사용하기 시작했으면 그 멤버의 무엇을 바꾸는 일은 매우 힘든일이 된다.
* protected는 public보다 많이 보호받고 있는 것이 절대로 아니다.


# 항목 23: 멤버 함수보다는 비멤버 비프렌드 함수와 더 가까워지자

### 비멤버 함수를 사용하면 패키징 유연성이 높아지는 장점이 있으며 컴파일 의존도도 낮추고 확장성도 높일 수 있다.

* 비멤버 프렌드 함수는 어떤 클래스의 private 멤버 부분을 접근할 수 있는 함수의 개수를 늘리지 않는다.
    * 이 이야기는 non-friend 함수에만 적용된다.
    * 함수는 어떤 클래스의 비멤버가 되어야 한다는 것이 그 함수는 다른 클래스의 멤버가 될 수 없다.
    * c++에서는 같은 네임스페이스 안에 둘 수도 있다.
````c++
namespace WebBrowserStuff {
  class WebBrowser { ... };
  void clearBrowser(WebBrowser& wb);
  ...
}
````
* 같은 네임스페이스 아래에 있는 것들이 꼭 한 헤더에 모두 선언되어야 할 필요는 없다.
    * 표준 c++ 라이브러리가 이런 식으로 되어있는데, std::라는 네임스페이스 아래 있기는 하지만 vector 기능만 필요한 사용자는 굳이 <memory>를 include 할 필요가 없는 식이다. 


# 항목 24: 타입 변환이 모든 매개변수에 대해 적용되어야 한다면 비멤버 함수를 선언하자
### 암시적 타입 변환 (implicit type conversion)
* 우리가 2와 2.0을 곱하면 자동으로 형변환이 되는데 이는 explicit으로 선언되지 않은 생성자가 있기 때문이다.
* 암시적 타입 변환에 대해 매개변수가 먹혀들려면 매개변수 리스트에 들어 있어야만 한다.
    * operator*를 비멤버 함수로 만들어서 컴파일러 쪽에서 모든 인자에 대해 암시적 타입 변환을 수행하도록 한다.
````c++
class Rational {
  ... // operator* 가 없다.
};

const Rational operator*(const Rational& lhs, const Rationl& rhs) // 이것은 비멤버 함수이다.
{
  return Rational(lhs.numerator() * rhs.numerator(), lhs.denominator() * rhs.denominator());
}

Rational oneFourth(1, 4);
Rational result;

result = oneFourth * 2; // 원래 되는 기능
result = 2 * oneFourth; // 이것도 이제는 된다.
````
* 위 예제에서 operator*는 완전히 Rational의 public 인터페이스만을 써서 구현할 수 있다.
* 멤버 함수의 반대는 프렌드 함수가 아니라 비멤버 함수이다.
    * 프렌드는 피할 수 있으면 피하자.
* 어떤 함수에 들어가는 모든 매개변수에 대해(this 포인터가 가르키는 객체도 포함) 타입 변환을 해 줄 필요가 있다면, 그 함수는 비멤버이어야 한다.


# 항목 25: 예외를 던지지 않는 swap에 대한 지원도 생각해 보자
### swap을 할 때 복사를 하면 손해보는 타입도 있다.
* pimpl 관용구
````c++
class WidgetImpl {
public:
  ...

private:
  int a, b, c;
  std::vector<double> v; // 많은 데이터가 있고 복사 비용이 높음!
  ...
};

class Widget { //pimpl 관용구를 사용
public:
  Widget(const Widget& rhs);
  Widget& operator=(const Widget& rhs) // Widget을 복사하기 위해 자신의 WidgetImpl 객체를 복사한다.
  {
    ...
    *pImpl = *(rhs.pImpl);
    ...
  }
  ...

private:
  WidgetImpl *pImpl; // Widget의 실제 데이터를 가진 객체에 대한 포인터
};
````
* 그래서 std::swap에다 알려준다. Widget 객체를 바꿀때에는 일반적인 방법 말고 내부의 pImpl 포인터만 맞바꾸라고.

### std::swap을 Widget에 대해 특수화 한다.
````c++
namespace std {
  template<> // 이 함수가 std::swap의 완전 템플릿 특수화 함수라는 것을 컴파일러에게 알려주는 부분
  void swap<Widget>(Widget& a, Widget&b) // <Widget>은 T가 Widget일 경우에 대한 특수화라는 것을 알려줌.
  {
    swap(a.pImpl, b.pImpl); //a와 b에 들어있는 pImpl 포인터에 접근하려고 하는데 이들은 private 멤버이다.
  }
}
`````
````c++
class Widget {
public:
  ...
  void swap(Widget& other)
  {
    using std::swap;
    swap(pImpl, other.pImpl);
  }
};

namespace std {
  template<> // 이 함수가 std::swap의 완전 템플릿 특수화 함수라는 것을 컴파일러에게 알려주는 부분
  void swap<Widget>(Widget& a, Widget&b) // <Widget>은 T가 Widget일 경우에 대한 특수화라는 것을 알려줌.
  {
    a.swap(b); // 컴파일되고 기존의 STL 컨테이너와 일관성도 유지한다.
  }
}
````
* 그러나 Widget과 WidgetImpl이 클래스가 아니라 클래스 템플릿이라면?
    * 위 처럼 하면 우리는 함수 템플릿을 부분적으로 특수화 해달라고 컴파일러에게 요청하는데, c++는 클래스 템플릿에 대해서 부분 특수화를 허용하지만 함수 템플릿에 대해서는 허용하지 않는다.
* 이 때 오버로드 버전을 추가한다.
````c++
namespace std { // 문제는 이 네임스페이스가 std라는 것이다. c++규약상 std에 기능을 추가하면 결과를 장담하지 못한다..
  template<typename T>
  void swap(Widget<T>& a, Widget<T>& b) { a.swap(b); }
}
````
* 한 가지 방법은 다른 네임스페이스에 넣는 것이다.
* 그러나 꼭 std::swap을 특수화해야 할 이유가 생기기도 한다.

### 어떤 함수 템플릿을 만들 때 실행 중 swap으로 두 객체의 값을 바꾸어야 한다고 가정하면
1. std 안에 있는 일반형 버전을 사용 : 반드시 존재
2. std의 일반형을 특수화 한 버전 : 있을수도 없을수도
3. T 타입 전용의 버전 : 있을수도 없을수도
````c++
template<typename T>
void doSomething(T& obj1, T& obj2)
{
  using std::swap;
  ...
  swap(obj1, obj2);
  ...
}
````
* 이렇게 하면 c++의 이름탐색 규칙을 따라 전역 유효범위 혹은 타입 T와 동일한 네임스페이스 안에 T 전용의 swap이 있는지 찾는다.
* 전용이 없으면 std::swap을 볼수 있게 해 주었기 때문에 std를 쓰게끔 결정할수 도 있다.
* std::swap(obj1, obj2); 이렇게 한정자를 붙여서 호출하지 말것.

### swap 호출시의 상황
* 표준 제공하는 swap이 충분한 성능을 보이면 궂이 만들지 말자.
* 만약 아니라면
    * swap을 만들고 이를 public 멤버 함수로 둔다. 예외를 던지지 않는다.
    * 클래스 혹은 템플릿이 들어있는 네임스페이스와 같은 네임스페이스에 비멤버 swap을 만들어 넣는다. 그리고 1번의 swap 멤버 함수를 이 비멤버 함수가 호출한다.
    * 새로운 클래스를 만들고 있다면 그 클래스에 대한 std::swap의 특수화 버전을 준비한다. 이 특수화 버전에서도 swap멤버 함수를 호출한다.
* 사용자 입장에서 swap을 호출할 때 호출하는 함수가 std::swap을 볼 수 있도록 using 선언을 포함시킨다. 네임한정자는 없이 호출한다.

