# CSharp-Study
C# 공부 기록 노트
함수(Function)
필요할 때 불러서 실행하는 코드 묶음
어떤 동작을 하나로 묶어둔 작은 실행 단위

메서드(Method)
클래스 안에 있는 함수
클래스의 데이터와 동작을 함께 다룰 때 사용됨

return
함수가 실행 결과를 되돌려주는 값

void
“이 함수는 아무 것도 돌려주지 않아”를 의미
→ 출력만 한다든지, 동작만 하는 함수에서 사용 (결과가 필요한 상황이면 void를 쓰면 안 됨)

static
객체를 만들 필요 없이 클래스 이름으로 바로 호출 가능한 함수
공통 기능, 유틸리티 함수, Main과 같은 시작 함수에서 사용됨

class
서로 관련된 변수 + 함수들을 묶고 싶을 때 사용

Fibonacci
앞의 두 숫자를 더해서 다음 숫자를 만드는 수열 

ex.
0 + 1 = 1
1 + 1 = 2
1 + 2 = 3
2 + 3 = 5
3 + 5 = 8
5 + 8 = 13
(1,2,3,5,8,13)

foreach //리스트에서 하나씩 꺼내서 쓰기
int[] Fibonacci = new int[] { 0, 1, 1, 2, 3, 5, 8, 13 };

foreach (int element in Fibonacci)
{
    Console.WriteLine(element + "_");
}
Console.Write("end"); //배열 Fibonacci 안에 있는 값들을 처음부터 끝까지 하나씩 element에 넣어서 실행

while //조건이 참인지 먼저 검사하고 나서 반복 실행하는 구조
int i = 0;
while (i < 10)
{
    i++;
}
Console.Write(i); //처음에 i는 0, while 문에서 조건 i < 10이 true인 동안 반복, 루프 안에서 i를 계속 1씩 증가, i가 10이 되면 조건이 false가 되어 종료(마지막 출력 값 10)

do while //코드를 먼저 한 번 실행하고 나서 조건을 검사하는 구조
int i = 0;
do
{
    i++;
} while (i < 0);

Console.Write(i); //코드 딱 한 번은 무조건 실행됨, i++ 해서 i는 1이 됨, while 조건 i < 0 비교 → false, 종료(마지막 출력 값 1)

