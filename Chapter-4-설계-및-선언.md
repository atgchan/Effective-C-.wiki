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


