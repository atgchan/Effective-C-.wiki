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

## const를 사용하자
* 함수 선언문에 있어서 const는 함수 반환 값, 각각의 매개변수, 멤버 함수 앞에 붙을 수 있고, 함수 전체에 대해서 붙일 수 있다.
### 상수 멤버 함수
* 

