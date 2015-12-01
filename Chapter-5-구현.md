#항목 26. 변수 정의는 늦출 수 있는 데까지 늦추자.

````c++
std::string encryptPassword(const std::string& password)
{
  ...
  std::string encrypted(password); //변수의 생성과 동시에 초기화, 복사 생성자 사용.
  encrypt(encrypted);
  return encrypted;
}
````
* 이렇게 하면 쓰지도 않을 변수의 생성을 막고 불필요한 기본 생성자 호출도 일어나지 않는다.
* 변수의 의미가 명확한 상황에서 초기화.

### 루프에서는 어떻게 할까?
````c++
//방법 A
Widget w;
for(int i=0; i<n; i++)
{
  w = i;
}

//방법B
for(int i=0; i<n; i++)
{
  Widget w(i);
}
````
* 방법 A의 경우 w라는 이름을 볼 수 있는 유효범위가 증가함으로 유지보수성이 안좋아질 수 있음.
* n번 대입하는 것이 생성자-소멸자 쌍 보다 비용이 덜 들고, 전체 코드에서 수행성능에 민감한 부분이 아닐 경우 B의 방법으로 가자.


# 항목 27. 캐스팅은 절약! 또 절약!

### c++스타일의 캐스팅
* const_cast<T>(표현식)
    * 객체의 constness를 없애는 용도로 사용한다. 
* dynamic_cast<T>(표현식)
    * 안전한 다운캐스팅을 사용한다(객체가 어떤 클래스 상속 계통에 속한 특정 타입인지 아닌지를 결정하는 작업에 쓰임).
    * 신경쓰일정도로 런타임 비용이 높은 캐스트 연산자.
* reinterpret_cast<T>(표현식)
    * 포인터를 int로 바꾸는 등의 하부 수준 캐스팅을 위해 만들어진 연산자.
* static_cast<T>(표현식)
    * 암시적 변환을 강제로 진행할 때 사용(int를 double로 바꾸거나 비상수 객체를 상수 객체로 바꾸는 등).
    * 타입 변환을 거꾸로 수행하는 용도로도 쓰임(void*를 일반 타입의 포인터로 바꾸거나 기본 클래스 포인터를 파생 클래스 포인터로 바꾸는 등).
* 항상 c++스타일의 캐스팅을 사용하자.

### 캐스팅을 하면 코드가 만들어진다.
* int를 double로 캐스팅하면 컴퓨터 아키텍쳐의 표현구조가 다르기 때문에 코드가 생성됨.
* c++에서는 객체 하나가 가질수 있는 주소가 하나가 아닐 수 도 있다.
    * 다중 상속이 되면 항상 생기지만 단일 상속에서도 가끔 이런다.
    * c++을 쓸 때에는 데이터가 어떤 식으로 메모리에 박혀있을지 확실하지 단언할 수 없다..-_-

### dynamic_cast가 느린 이유
* 일부 구현환경은 strcmp를 통해서 비교한다.
* 그래도 꼭 써야하는 상황이 오면 다음과 같이 피해가보자..

1. 파생 클래스 객체에 대한 포인터를 컨테이너에 담아둠으로써 각 객체를 기본 클래스 인터페이스를 통해 조작할 필요를 없앤다.
````c++
class Window() {...};

class SpecialWindow: public Window{
public:
  void blink();
  ...
}

typedef std::vector<std::tr1::shared_ptr<SpecialWindow> > VSPW;
VSPW winPtrs;

for(VSPW::iterator iter = winPtrs.begin(); iter != winPtrs.end(); ++iter)
{
  (*iter)->blink();
}
//하지만 이렇게 하면 winPtrs에 Window 객체를 저장할 수는 없다.
````

2. 원하는 조작을 가상함수 집합으로 정리해서 기본 클래스에 넣어둔다.
````c++
class Window {
public:
  virtual void blink() {} //가상함수의 기본구현이 좋지 않은 방법이기는 함.. 항목 34 참조.
  ...
}

class SpecialWindow: public Window {
public:
  virtual void blink() {...}
  ...
}
//이제 Window타입을 모두 담을 수 있는 컨테이너를 만들고 담은 뒤 blink()를 호출하면 dynamic_cast없이 blink()를 호출할 수 있다.
````
* 그래도 안쓰는게 좋다.
* 정 써야하면 캐스팅을 해야하는 코드를 내부 함수 속에 몰아놓고 그 안에서 일어나는 일들은 함수 외부에서 알 수 없도록 인터페이스로 막아두는 식으로 해결하자.



# 항목 28. 내부에서 사용하는 객체들에 대한 '핸들'을 반환하는 코드는 되도록 피하자
* private으로 선언된 객체를 참조자로 반환해버리면 맘대로 조작이 가능하다..
    * 반환 타입에 const만 붙여주어도 해결할 수 있다.
    * 복사를 하지 않으니까 성능도 챙기고 안전성도 챙기고!
* 그러나 여전히 참조자를 반환하는 것은 그대로이다.
    * 내부에서 임시 객체가 만들어졌다가 참조자를 반환하고 소멸되면 주소값만 남고 정작 값은 사라진다.
    * 이러한 현상을 무효참조 핸들이라고 한다.


# 항목 29. 예외 안전성이 확보되는 그날 위해 싸우고 또 싸우자!

### 예외 안전성을 가진 함수라면 이렇게 동작해야 한다.
* 자원이 새도록 만들지 않는다.
    * lock mutax를 하고 delete, new를 하고 unlock mutax를 하는 함수가 있다고 하면 new에서 예외가 발생하는 경우 mutax가 unlock되지 않는다.
* 자료구조가 더럽혀지는 것을 허용하지 않는다.
    * new 에서 예외가 발생하면 delete가 된 채 그대로이고 delete와 new 사이에 들어있는 코드도 다 실행이 된다.

### 해결 방법
* 자원 누출 해결
    * Lock이라는 자원관리 전담 클래스를 사용하여 mutax가 필요 없어진 시점에 바료 해제할 수 있도록 한다.

### 예외 안전성을 갖춘 함수는 다음 중 한가지를 보장하여야 한다.
* 기본적인 보장
    * 함수 동작 중 예외가 발생하면 실행중인 프로그램에 관련된 것들을 모두 유효한 상태로 유지한다.
    * 모든 클래스 불변속성이 만족된 상태.
    * 하지만 프로그램의 상태가 어떤지 정확히 예측이 안될 수 도 있음(함수를 만든 사람의 의지에 따라서 달라짐).
* 강력한 보장
    * 함수 동작 중 예외가 발생하면 프로그램의 상태를 절대로 변경하지 않겠다는 보장.
    * atomic한 동작임(호출이 실패하면 아예 호출이 없었던 것 처럼 프로그램 상태가 되돌아감).
    * 기본 보장보다 사용하기 쉽다. 함수 호출 후 상태가 완료되거나/ 아예 안불렀거나 둘 중 하나이기 때문.
* 예외불가 보장
    * 예외를 절대로 던지지 않겠다는 보장.
    * 기본제공 타입에 대한 모든 연산은 예외불가가 보장된다.
    * 함수가 어떤 특성을 갖느냐는 '구현'이 결정한다.
* 현실적으로 기본보장이나 강력한 보장 중 고르게된다. STL도 그러는데!

````c++
class PrettyMenu {
private: 
  ...
  Mutex mutex;
  std::shared_ptr<Image> bgImage;
  int imageChange;
  ...
};

void PrettyMenu::changeBackground(std::istream& imgSrc)
{
  Lock m1(&mutex);
  bgImage.reset(new Image(imgSrc)); //이 함수가 호출되려면 new~ 가 제대로 생성되어야 한다.
  ++imageChanges;
}
````
* 마지막 부분은 매개변수인 imgSrc이다. 
* new Image가 실행되다가 예외를 일으킬 때 그 시점에 입력 스트림의 읽기 표시자가 이동한채로 남아있을 수 있다.

## PIMPL 관용구
* 복사하고, 연산을 한 뒤 성공적이면 swap하는 방법.
````c++
struct PMImpl {
  std::shared_ptr<Image> bgImage;
  int imageChanges;
};

class PrettyMenu {
private:
  Mutex mutex;
  std::shared_ptr<PMImpl> pImpl; //진짜 값 
};

void PrettyMenu::changeBackground(std::istream& imgSrc)
{
  using std::swap;

  Lock m1(&mutex);

  std::shared_ptr<PMImpl> pNew(new PMImpl(*pImpl)); //값을 복사한다.
  pNew->bgImage.reset(new Image(imgSrc));
  ++pNew->imageChanges;

  swap(pImpl, pNew); //여기까지 잘 왔으면 swap
}
````

* 메모리와 자원은 더 잡아먹지만 강력한 보장이 된다.
* 하지만 만약 복사와 swap 사이에서 일어나는 연산 중 강력한 보장이 되지 않는 것이 있다면, 전체적인 강력한 보장이 깨진다.
* 실제로 모두 강력한 연산을 만족시키기는 힘듬.