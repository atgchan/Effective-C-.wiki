# Chapter 1
## C++은 4개 언어의 집합체이다.
### 4개 언어란 C, 객체지향으로써의 C++, Template, STL 이다.
* C++의 효과적인 프로그래밍 규칙은 경우에 따라 달라진다.
* 그 경우란, C++의 어떤 부분을 사용하느냐 이다.

## #define을 쓰려거든 const, enum, inline을 떠올리자
### #define을 const로 교체하기
````c++
const double AspectRatio = 1.653;
````
* #define은 컴파일러가 숫자 상수로 처리하기때문에 이름이 보이지 않아 디버깅할 때 어려움을 겪을 수 있다.
* const 상수는 상수가 여러번 사용될 경우 최종 코드의 크기가 줄어들 수 있다.

### 상수 포인터를 정의하는 경우 포인터는 꼭 const로 선언해주어야 한다.
````c++
const char* const authorName = "Scott Meyers";
`````

### 클래스 상수를 정의하는 경우 그 사본 개수가 한 개를 못 넘게 하려면 static을 사용한다.
````c++
class GamePlayer{
private:
    static const int NumTurns = 5;
    int scores[NumTurns];
    ...
};
````
* 정적 멤버로 만들어지는 정수류 타입의 클래스 내부 상수는 선언(declaration)만 되어도 괜찮다.
* 포인터를 참조하거나, 예외적으로 정의를 해야 되는 경우는 정의 구현 파일에 아래와 같이 한다.
````c++
const int GamePlayer::NumTurns;
````
* 위에서 초기값이 있으면 안되는 이유는 클래스 상수의 초기값은 해당 상수가 선언된 시점에서 주어지기 때문.
* 만약 오래된 컴파일러에서 클래스 멤버 선언에서 값을 초기화 하는것을 불편해하면 enum을 사용할 수 있다.

### enum hack
````c++
class GamePlayer {
private:
    enum { NumTurns = 5 };
    int scroes[NumTurns];
};
`````
* enumerator 타입의 값은 int가 놓일 곳에도 쓰일 수 있다는 C++의 특징을 적극 활용한 방법
* 위와 같은 방법을 enum hack 이라고 부르며 유용하게 사용될 수 있다.
    * enum hack의 경우 보다 #define에 가깝다.
    * enum의 주소를 취하는 것은 불법이며, 안전하게 const 객체에 대한 메모리를 컴파일러가 만들지 않는다. 
     
### #define으로 매크로를 정의하지 말고 inline 함수에 대한 템플릿을 준비하자
````c++
template<typename T>
inline void callWithMax(const T& a, const T& b)
{
    f(a > b ? a : b);
}
````
* 잘 못 쓰기는 어렵게, 잘 쓰기는 쉽게 만들어야 한다.
* #define 매크로 함수의 경우 컴파일 시점에 문자가 그대로 치환되는 것이기때문에 잘못쓰기 너무 쉬워진다.
    * 가능하면 다 뜯어내자
    * 내 의도와 상관없이 사용될 여지가 너무 높아짐

## const를 최대한 사용하자
* 함수 선언문에 있어서 const는 함수 반환 값, 각각의 매개변수, 멤버 함수 앞에 붙을 수 있고, 함수 전체에 대해서 붙일 수 있다.
### 상수 멤버 함수
* const를 사용하는 이유
    * 첫번 째 이유는 클래스의 인터페이스를 이해하기 좋게 하기 위해서.
    * 둘 째 이유는 C++핵심 기법 중 하나인 reference-to-const를 사용하기 위해서.
* const 있고 없고의 차이만 있는 멤버 함수들은 오버로딩이 가능하다.
* const라는 것
    * 비트수준 상수성(bitwise constness)
        * 어떤 멤버 함수가 그 객체의 어떤 데이터도 건드리지 않는 것.
        * C++에서 정의하고 있는 상수성.
    * 논리적 상수성(logical constness)
        * mutable 을 사용하여 사용자 수준에서의 const를 유지한다.

### 상수 및 비상수 멤버 함수에서 코드 중복을 피하는 방법
````c++
class TextBlock {
public:
    ...
    const char& operator[](std::size_t position) const
    {
        ...
        ...
        return text[position];
    }

    char& operator[](std::size_t position)
    {
        return
            const_cast<char&>(                  // op[]의 반환 타입에 캐스팅을 적용, const를 떼어냅니다.
                static_cast<const TextBlock&>   // *this의 타입에 const를 붙입니다.
                (*this)[position]               // op[]의 상수 버전을 호출합니다.
            );    
    }
    ...
};
````
* 무한 재귀 호출을 피하기 위해 상수 operator[]를 호출하고 싶다고 이야기를 해줘야함.
* 직접적인 방법이 없음으로 *this의 타입캐스팅을 차선책으로 사용.


## 객체를 사용하기 전에 반드시 초기화하자
### 가장 좋은 방법은 모든 객체를 사용하기 전에 항상 초기화 하는 것
* C++11 에서는 헤더 클래스 맴버 변수 선언과 동시에 초기화를 할 수 있다.
* 클래스 데이터 멤버는 그들이 선언된 순서대로 초기화 된다.

### 서로 다른 번역 단위에 정의된 비지역 정적 객체들 사이의 상대적인 초기화 순서는 정해져 있지 않다.
* 해결 방법으로 비지역 정적 객체를 하나씩 맡는 함수를 준비하고 이 안에 각 객체를 넣는다.
* 함수 속에서도 이들은 정적 객체로 설정하고, 그 함수에서는 이들에 대한 참조자를 반환한다.
````c++
class FileSystem{...};
FileSystem& tfs()
{
    static FileSystem fs;
    return fs;
}

class Directory{...};
Directory::Directory( params )
{
    ...
    std::size_t disks = tfs().numDisks();
    ...
}

Directory& tempDir()
{
    static Directory td;
    return td;
}
````


