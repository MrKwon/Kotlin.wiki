## 패키지 정의
패키지 세부사항(Package Specification)은 소스 파일의 최상단에 위치해야 한다.
```
package my.demo

import java.util.*
```
디렉터리들과 패키지들을 일치시킬 필요는 없다. 소스 파일은 파일 시스템에 임의로 배치할 수 있다.

## 함수 정의
1. 두 개의 ``Int`` 매개변수(parameter)와 반환 자료형이 ``Int``인 경우
```
fun sum(a: Int, b: Int): Int {
    return a + b
}
```

2. 함수 몸통에 표현식이 하나인 경우 그리고 반환 자료형을 유추할 수 있는 경우
```
fun sum(a: Int, b: Int) = a + b // 1번과 동일한 기능을 한다.
```

3. 의미 없는 값(no meaningful value)을 리턴하는 함수의 경우(Unit - C/C++, Java의 반환형 void)
```
fun printSum(a: Int, b: Int): Unit { // Unit 은 반환값이 없는 경우를 말한다.
    println("$a 와 $b 의 합은 ${a + b} 이다.")
}
```

4. 반환 자료형 ``Unit``은 생략될 수 있다.
```
fun printSum(a: Int, b: Int) {
    println("$a 와 $b 의 합은 ${a + b} 이다.")
}
```

## 변수 정의
``val`` 키워드를 이용하여 읽기 전용(Read-only) 지역변수들을 정의할 수 있다.
이 변수들은 딱 한번 배정(assign)할 수 있다.
```
val a: Int = 1 // 즉시 배정(immediate assignment)
val b = 2 // `Int`형으로 유추(inferred)됨
val c: Int // 초기화를 하지 않고 선언할 경우 자료형이 필요함
c = 3 // 배정을 미룸(deferred assignment)

``var`` 키워드를 이용하면 변수들을 재배정할 수 있다.
```
var x = 5 // `Int`형으로 유추(inferred)됨
x += 1
```

상위 레벨의 변수들(Top-level variables)
```
var PI = 3.14
var x = 0

fun incrementX() {
    x += 1
}
```

## 주석
Java와 JavaScript와 같이 Kotlin은 한 줄(end-of-line) 주석과 블록(block) 주석을 제공한다.
```
// 이건 한 줄 주석

/* 이건 여러 줄에
   대한 블록 주석. */
```

~~Java와 다르게, Kotlin 에서의 블록 주석은 내포(nested)될 수 있다.~~

## 템플릿 문자열(String templates) 사용
```
var a = 1
// 템플릿 안에서의 간단한 이름(simple name)
val s1 = "a is $a" // $a

a = 2
// 템플릿 안에서의 임의의 표현식(arbitrary expression)
var s2 = "${s1.replace("is", "was")}, but now is $a" // ${s1.replace("is", "was")}
```

## 조건문(Conditional Expression) 사용
```
fun maxOf(a: Int, b: Int): Int {
    if (a > b) {
        return a
    } else {
        return b
    }
}
```
if 를 사용하면서 표현식이 하나 있는 경우
```
fun maxOf(a: Int, b: Int) = if (a > b) a else b
```

## nullabe 값과 null 체크하기
``null`` 값이 가능하다면 참조(reference)는 반드시 명시적으로 nullable을 표시해야 한다.

``str``이 정수를 포함하지 않는다면 ``null``을 반환한다.
```
fun parseInt(str: String): Int? {
    // ...
}
```

nullable 값을 반환할 수 있는 함수를 사용하면:
```
fun printProduct(arg1: String, arg2: String) {
    val x = parseInt(arg1)
    val y = parseInt(arg2)

    // x나 y가 null일 수도 있기 때문에 x * y 연산을 사용하여 에러를 넘겨준다
    if ( x != null && y != null) {
        //