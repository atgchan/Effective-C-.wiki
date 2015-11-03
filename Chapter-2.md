#Chapter 2 - 생성자, 소멸자 및 대입 연산자

## 항목 5: C++가 은근슬쩍 만들어 호출해 버리는 함수들에 촉각을 세우자

### 자동으로 생성되는 함수
* 모두 기본 형태로 생성됨
    * 복사 생성자
    * 복사 대입 연산자
    * 소멸자
````c++
class Empty {
public:
    Empty() {...} // 기본 생성자 Empty e1;
    Empty(const Empty& rhs) {...} // 복사 생성자 Empty e2(e1);
    ~Empty() {...} // 소멸자

    Empty& operator=(const Empty& rhs) {...} // 복사 대입 연산자 e2 = e1;
};
````
* 생성자가 선언되어있으면 기본 생성자를 만들지 않는다.
* 참조자를 데이터 멤버로 갖고 있는 클래스에 대입 연산을 지원하려면 직접 복사 대입 연산자를 정의해 주어야 한다.
* 데이터 멤버가 상수 객체인 경우에도 컴파일러가 비슷하게 동작.
    * 상수 멤버를 수정하는 것은 문법에 어긋나기 때문.

## 항목 6: 컴파일러가 만들어낸 함수가 필요 없으면 확실히 이들의 사용을 금해 버리자

### 사본을 만들면 안되는 객체가 있을 때
* 복사 생성자와 복사 대입 연산자를 private 멤버로 선언하면 기본 버전이 만들어지지 않고 비공개 접근성이므로 외부로부터의 호출을 차단할 수 있다.
* friend 사용으로 인한 호출을 막기 위해서 private 멤버로 선언하고 구현하지 않는 방법을 사용하기도 한다.
````c++
class HomeForSale {
public:
    ...
private:
    ...
    HomeForSale(const HomeForSale&);
    HomeForSale& operator=(const HomeForSale&);
};
`````
* 링크 시점 에러를 컴파일 시점으로 옮기기 위해서 private으로 선언하되, 별도의 클래스에 넣고 이것으로부터 HomeForSale을 파생시킨다.
````c++
class Uncopyable {
protected:
    Uncopyable() {}
    ~Uncopyable() {} // 소멸자는 가상 소멸자가 아니어도 됨.
private:
    Uncopyable(const Uncopyable&);
    Uncopyable& operator=(const Uncopyable&);
};

class HomeForSale: private Uncopyable {
...
};
````

## 항목 7: 다형성을 가진 기본 클래스에서는 소멸자를 반드시 가상 소멸자로 선언하자

* 객체 삭제를 사용자에게 전가하는 것은 에러 발생에 노출될 소지가 있다.
* 기본 클래스 포인터를 통해 파생 클래스 객체가 삭제될 때 그 기본 클래스에 비가상 소멸자가 들어있으면 프로그램 동작은 미정.

### 가상 함수를 C++에서 구현하려면 클래스에 별도의 자료구조가 하나 들어가야 한다.
* 이 자료구조는 프로그램 실행 중에 주어진 객체에 대해 어떤 가상 함수를 호출해야 하는지를 결정하는데 쓰이는 정보.
* 대개 vptr이라는 이름으로 불린다.
    * 가상 함수의 주소, 즉 포인터들의 배열을 가르키고 있으며 이는 vtbl이라고 불린다.
    * 가상함수가 하나라도 있는 클래스는 반드시 그와 관련된 vtbl을 가지고 있다.

### 추상 클래스로 만들고 싶은 클래스에 순수 가상 소멸자를 선언하자.
````c++
class AWOV{
public:
    virtual ~AWOV() = 0;
};
````
* 소멸자가 동작하는 순서
    * 상속 계통 구조에서 가장 말단에 있는 파생 클래스의 소멸자가 먼저 호출됨
    * 기본 클래스 쪽으로 거쳐 올라가면서 각 기본 클래스의 소멸자가 하나씩 호출된다.
* 이 규칙은 다형성을 가진 기본 클래스에만 적용된다는 사실!

## 항목 8: 예외가 소멸자를 떠나지 못하도록 붙들어 놓자

* 만약 소멸자 안에서 호출된 함수가 예외를 던질 가능성이 있다면, 어떤 예외이든지 소멸자에서 모두 받아낸 후에 삼켜버리든지 프로그램을 끝내든지 해야 한다.
* 어떤 클래스의 연산이 진행되다가 던진 예외에 대해 사용자가 반응을 해야 할 필요가 있다면, 해당 연산을 제공하는 함수는 반드시 소멸자가 아닌 보통의 함수어야 한다.
````c++
class DBConn {
public:
    ...
    void close()
    {
        db.close();
        closed = true;
    }
    
    ~DBConn()
    {
        if(!closed)
        try {
            db.close();
        }
        catch (...) {
            close 호출이 실패했다는 로그 작성;
            ...
        }
    }

private:
    DBConnection db;
    bool closed;
};
````

## 항목 9: 객체 생성 및 소멸 과정 중에는 절대로 가상 함수를 호출하지 말자
### 기본 클래스의 생성자가 호출될 동안에는, 가상 함수는 절대로 파생 클래스 쪽으로 내려가지 않는다.
* 기본 클래스 생성자는 파생 클래스 생성자보다 앞서서 실행된다.
* 때문에, 기본 클래스 생성자가 돌아가고 있을 시점에 파생 클래스 데이터 멤버는 아직 초기화된 상태가 아니다.

### 파생 클래스 객체의 기본 클래스 부분이 성생되는 동안, 그 객체의 타입은 바로 기본 클래스이다.
* 아예 초기화된 상태가 아니기 때문에 아예 없었던 것처럼 취급한다.

### 기본 함수가 실행되는데, 그 안에 가상함수가 들어있는 꼬인 경우라면?
````c++
class Transaction {
public:
    explicit Transaction(const std::string& logInfo);
    void logTransaction(const std::string& Loginfo) const;
};

Transaction::Transaction(const std::string& LogInfo)
{
   ...
   logTransaction(LogInfo); // 가상함수를 호출하고 있음.
}

class BuyTransaction: public Transaction {
public:
   BuyTransaction( parameters )
      : Transaction(createLogString( parameters ))
   {...}
   ...

private:
   static std::string createLogString( parameters );
};
````
* 해결법은?
    * logTransaction을 Transaction 클래스의 비가상 멤버 함수로 바꾼다.
    * 파생 클래스의 생성자들이 필요한 로그 정보를 Transaction의 생성자로 넘기는 규칙을 만든다.

````c++
class Transaction
{
	public:
		explicit Transaction(const std::string logInfo);
		void logTransaction(const std::string& logInfo) const; //이제 비가상 함수
		...
};

Transaction::Transaction(const std::string& logInfo)
{
	...
	logTransaction(logInfo);
}

class BuyTransaction: public Transaction
{
	public:
		BuyTransaction( parameters )
		: Transaction(createLogString( parameters ))
		{ ... }

	...

	private:
		static std::string createLogString( parameters );
};
````

* 미초기화된 데이터 멤버는 정의되지 않은 상태에 있다.

##항목 10: 대입 연산자는 *this의 참조자를 반환하게 하자
###c++의 대입연산자는 여러 개가 사슬처럼 엮일 수 있다.
* 이러한 기능을 위해서 convention으로 대입 연산자가 좌변 인자에 대한 참조자를 반환하도록 구현하자.
* 단순 대입 연산자 이외에도 모든 연산자에 마찬가지로 적용한다.
````c++
class Widget
{
public:
	...
	Widget& operator=(const Widget& rhs)
	{
		...
		return *this;
	}
	
	Widget& oprator+=(const Widget& rhs)
	{
		...
		return *this;
	}
};
````

##항목 11: operator=에서는 자기대입에 대한 처리가 빠지지 않도록 하자
### self assignment란 어떤 객체가 자기 자신에 대해 대입 연산자를 적용하는 것을 말한다.
````c++
class Widget { ... };

Widget w;
...

w = w; //자기에 대한 대입

a[i] = a[j]; //자기대입의 또 다른 가능성

*px = *py; //또 다른 가능성
````
* 위와 같은 자기 대입은 여러 곳에서 하나의 객체를 참조하는 상태라고 불린다.(aliasing)
````c++
Widget&
Widget::operator=(const Widget& rhs)
{
   if (this == &rhs) return *this; //전통적인 방식의 identity test

   delete pb;
   pb = new Bitmap(*rhs.pb);
   return *this;
}
````
* 위에서 문제는 *this 객체와 rhs가 같은 객체일 가능성이 있다는 것이다.
* 이럴 경우 delete 연산자가 rhs객체까지 적용되 버린다. 
* 전통적인 방식의 identity test는 작동은 하지만 이전 버전의 operator=은 자기대입에 안전하지 못할 뿐만 아니라 예외에도 안전하지 않다.
   * 만약 new Bitmap에서 예외가 터지게 되면 Widget 객체는 삭제된 Bitmap을 가리키는 포인터를 껴안고 홀로 남게 된다.

### 복사 후 맞바꾸기 기법
````c++
class Widget
{
   ...
   void swap(Widget& rhs);
   ...
}

Widget& Widget::operator=(const Widget& rhs)
{
   Widget temp(rhs);
   swap(temp);
   return *this;
}
````
