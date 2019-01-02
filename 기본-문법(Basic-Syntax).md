## 패키지 정의
패키지 세부사항(Package Specification)은 소스 파일의 최상단에 위치해야 한다.
```
package my.demo

import java.util.*
```
디렉터리들과 패키지들을 일치시킬 필요는 없다. 소스 파일은 파일 시스템에 임의로 배치할 수 있다.

[패키지 더 보기](https://github.com/MrKwon/Kotlin/wiki/Packages)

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

[함수 더 보기](https://github.com/MrKwon/Kotlin/wiki/Functions)

## 변수 정의
``val`` 키워드를 이용하여 읽기 전용(Read-only) 지역변수들을 정의할 수 있다.
이 변수들은 딱 한번 배정(assign)할 수 있다.
```
val a: Int = 1 // 즉시 배정(immediate assignment)
val b = 2 // `Int`형으로 유추(inferred)됨
val c: Int // 초기화를 하지 않고 선언할 경우 자료형이 필요함
c = 3 // 배정을 미룸(deferred assignment)
```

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

[프로퍼티와 필드](https://github.com/MrKwon/Kotlin/wiki/Properties-and-Fields) 함께 보기

## 주석
Java와 JavaScript와 같이 Kotlin은 한 줄(end-of-line) 주석과 블록(block) 주석을 제공한다.
```
// 이건 한 줄 주석

/* 이건 여러 줄에
   대한 블록 주석. */
```

~~Java와 다르게, Kotlin 에서의 블록 주석은 내포(nested)될 수 있다.~~

주석에 대한 정보 (Kotlin 코드 문서)[]에서 더 보기

## 템플릿 문자열(String templates) 사용
```
var a = 1
// 템플릿 안에서의 간단한 이름(simple name)
val s1 = "a is $a" // $a

a = 2
// 템플릿 안에서의 임의의 표현식(arbitrary expression)
var s2 = "${s1.replace("is", "was")}, but now is $a" // ${s1.replace("is", "was")}
```

[템플릿 문자열]() 더 보기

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

조건문 더 보기

## nullabe 값과 null 체크하기
``null`` 값이 가능하다면 참조(reference)는 반드시 명시적으로 nullable을 표시해야 한다.

``str``이 정수를 포함하지 않는다면 ``null``을 반환한다.
```
fun parseInt(str: String): Int? {
    // 아래의 printProduct를 동작시키기 위해 try - catch 문은 임의로 만들어봄
    try { // Int로 형 변환 시도
        return str.toInt()
    } catch (e: NumberFormatException) { // NumberFormatException 이 발생하면 null 반환
        return null
    }
}
```

nullable 값을 반환할 수 있는 함수를 사용하면:
```
fun printProduct(arg1: String, arg2: String) {
    val x = parseInt(arg1)
    val y = parseInt(arg2)

    // x나 y가 null일 수도 있기 때문에 x * y 연산을 사용하는 것이 에러를 넘겨줄 수 있다.
    if ( x != null && y != null) {
        // x 와 y 에 대하여 null 검사를 한 후 자동적으로 not-nullable로 캐스트(cast)된다.
        println(x * y)
    } else {
        println("'$arg1' 도 '$arg2' 도 number 가 아니다.")
    }
}
```

혹은
```
fun printProduct(arg1: String, arg2: String) {
    val x = parseInt(arg1)
    val y = parseInt(arg2)

    if (x == null) {
        println("Wrong number format in arg1: '$arg1'")
    }
    if (y == null) {
        println("Wrong number format in arg2: '$arg2'")

    // x 와 y 에 대하여 null 검사(check)를 한 후 자동적으로 not-nullable로 캐스트(cast)된다.
    print(x * y)
}
```

## 자료형 확인과 자동 캐스트(automatic casts)
``is`` 연산자는 표현식이 한 자료형의 인스턴스인지 아닌지 검사(check)한다. 만약 변경할 수 없는 하나의 지역변수 혹은 프로퍼티가 특정한 자료형으로 확인(check)되었다면, 명시적으로 캐스트할 필요가 없다.
```
fun getStringLength(obj: Any): Int? {
    if (obj is String) {
        // `obj`는 자동으로 이 분기(branch)에서 `String`으로 캐스트 된다.
        return obj.length
    }

    // `obj`는 형 검사 분기(type-checked branch) 밖에서도 여전히 `Any` 자료형이다.
    return null
}
```

혹은
```
fun getStringLength(obj: Any): Int? {
    if (obj !is String) return null

    // `obj`는 이 분기(branch)에서 자동으로 `String`으로 캐스트 된다.
    return obj.length
}
```

혹은
```
fun getStringLength(obj: Any): Int? {
    // `&&`의 오른쪽에서 `obj`는 자동으로 `String`으로 캐스트 된다.
    if (obj is String && obj.length > 0) {
        return obj.length
    }

    return null
}
```

## 반복문 for
```
val items = listOf("apple", "banana", "kiwifruit")
for (item in items) {
    println(item)
}
```

혹은
```
val items = listOf("apple", "banana", "kiwifruit")
for (index in items.indices) {
    println("item at $index is ${items[index]}"
}
```

## 반복문 while
```
val items = listOf("apple", "banana", "kiwifruit")
var index = 0
while (index < items.size) {
    println("item at $index is ${items[index]}")
    index++
}
```

## when 표현식
```
fun describe(obj: Any): String =
    when (obj) {
        1          -> "One"
        "Hello"    -> "Greeting"
        is Long    -> "Long"
        !is String -> "Not a string"
        else       -> "Unknown"
    }
}
```

## 범위(Ranges) 사용
``in`` 연산자를 사용하여 범위 안에 숫자(number)가 있는지 없는지 확인한다.
```
val x = 10
val y = 9
if (x in 1..y+1) {
    println("fits in range")
}
```

범위 밖에 숫자(number)가 있는지 없는지 확인한다.
```
val list = listOf("a", "b", "c")

if (-1 !in 0..list.lastIndex) {
    println("-1 는 범위 밖에 있음")
if (list.size !in list.indices) {
    println("리스트 사이즈 역시, 유효한 리스트 인덱스 밖에 있음")
}
```

범위 전체를 반복
```
for (x in 1..5) {
    print(x) // 12345
}
```

혹은 수열을 반복(간격을 지정하여 반복)
```
for (x in 1..10 step 2) {
    print(x) // 13579
}
```

## 컬렉션(Collections)
한 컬렉션을 반복하기
```
val items = listOf("apple", "banana", "kiwifruit")
for (item in items) {
    println(item) // apple\nbanana\nkiwifruit
}
```

``in``연산자를 사용하여 컬렉션이 한 객체를 포함하고 있는지 아닌지 확인
```
val items = listOf("apple", "banana", "kiwifruit")
when {
    "orange" in items -> println("juicy")
    "apple" in items -> println("apple is fine too")
}
```

컬렉션을 거르(filter)고 맵(map)하기 위해 람다표현식을 사용
```
val fruits = listOf("banana", "avocado", "apple", "kiwifruit")
fruits
  .filter { it.startsWith("a") }
  .sortedBy { it }
  .map { it.toUpperCase() }
  .forEach { println(it) }
```

## 기초적인 클래스와 인스턴스 생성
```
val rectangle = Rectangle(5.0, 2.0) // `new` 키워드가 필요없음
val triangle = Triangle(3.0, 4.0, 5.0)
