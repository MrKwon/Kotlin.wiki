## 함수 정의
Kotlin의 함수는 ``fun`` 키워드를 이용하여 정의한다.
```
fun double(x: Int): Int {
    return 2 * x
}
```

## 함수의 이용
함수 호출은 전통적인 접근 방식을 사용한다.
```
val result = double(2)
```

멤버 함수(member function)의 호출은 닷 표기법(dot notation)을 사용한다.
```
Sample().foo() // Sample 클래스의 인스턴스를 생성하고 foo를 호출
```

## 매개변수(Parameters)
함수 매개변수들은 파스칼 표기법(Pascal notation)을 사용하여 정의한다, i.e. *name:type*. 매개변수들은 콤마를 이용하여 분리한다. 각 매개변수는 반드시 명시적으로 형을 나타내야 한다.
```
fun powerOf(number: Int, exponent: Int) { ... }
```

## 디폴트 매개변수(Default Arguments)
함수 매개변수들은 상응하는 매개변수들이 생략되었을 때 사용되는 디폴트 값을 가질 수 있다. 디폴트 매개변수는 다른 프로그래밍 언어들과 비교하여 오버로드(overload)의 수를 줄일 수 있게 해준다.
```
fun read(b: Array<Byte>, off: Int = 0, len: Int = b.size) {...}
```

디폴트 값들은 ``=``를 이용하여 자료형과 값 뒤에 정의한다.

오버라이딩(overriding methods) 메소드는 항상 기본 메소드와 동일한 기본 매개변수 값을 사용한다. 하나의 디폴트 매개변수 값들을 가진 메소드를 오버라이딩 하는 경우 디폴트 매개변수 값들은 signature에서 생략해야 한다.
```
open class A {
    open fun foo(i: Int = 10) {...}
}

class B : A() {
    override fun foo(i: Int) {...} // 디폴트 값이 허용되지 않음
}
```

디폴트 매개변수가 디폴트 값이 없는 매개변수에 앞서있으면, 디폴트 값은 [이름 매개변수(named parameter)]()와 함께 쓰여야 한다.

```
fun foo(bar: Int = 0, baz: Int) {...}

foo(baz = 1) // 디폴드 값 bar = 0 이 사용됨
```

마지막 전달인자(argument) 람다가 괄호 밖의 함수 호출에 전달되면, 디폴트 매개변수(paramter)에 값을 전달하지 않아도 된다.

```
fun foo(bar: Int = 0, baz: Int = 1, qux: () -> Unit) {...}

foo(1) { println("hello") } // 디폴트 값 baz = 1 사용
foo { println("hello") } // 디폴트 값 bar = 0 과 baz = 1 사용
```

## 이름 매개변수(Named Argument)
함수 매개변수는 함수 호출시에 이름이 붙여질 수 있다. 이것은 함수가 여러 개의 매개변수를 가지고 있거나 디폴트 매개변수를 가지고 있을 때 편리한 방법이다.

아래에 함수가 주어져 있다.
```
fun reformat(str: String,
             normalizeCase: Boolean = true,
             upperCaseFirstLetter: Boolean = true,
             divideByCamelHumps: Boolean = false,
             wordSeparator: Char = ' ') {
    ...
}
```

이 함수는 디폴트 매개변수를 이용해 다음과 같이 호출할 수 있다.
```
reformat(str)
```

그러나, 디폴트 값을 사용하지 않고 함수를 호출하는 경우에는 호출은 다음과 같다.
```
reformat(str, true, true, false, '_') // 위치 매개변수(Positional Paramter)
```

이름 매개변수가 있으면 코드의 가독성을 더욱 높일 수 있다.
```
reformat(str: String,
         normalizeCase = true,
         upperCaseFirstLetter = true,
         divideByCamelHumps = false,
         wordSeparator = '_'
)
```
만약 모든 전달인자(argument)가 필요하지 않다면
```
reformat(str, wordSeparator = '_')
```

함수가 위치 전달인자(positional argument)와 이름 전달인자(named argument)로 호출될 때, 모든 위치 전달인자는 첫번째 이름 전달인자가 나오기 전에 위치해야 한다. 예를 들어, ``f(1, y = 2)``로 호출하는 것은 허용되지만, ``f(x = 1, 2)``는 허용되지 않는다.

[가변인자(Variable number of arguments, vararg)]() 는 **spread** 연산자를 이용하여 이름 전달 방식으로 전달할 수 있다.
```
fun foo(vararg strings: String) {...}

foo(strings = *arrayOf("a", "b", "c"))
```
Java bytecode는 함수 매개변수의 이름을 항상 저장하지 않기 때문에 Java의 함수 호출에서는 이름 전달인자 구문을 사용할 수 없다.

## Unit 반환 함수
함수가 쓸모 있는 값을 하나도 반환하지 않는다면, 그 함수의 반환형은 ``Unit``이다. ``Unit``은 딱 하나의 값 - ``Unit``만 있다. 이 값은 꼭 명시적일 필요는 없다.
```
fun printHello(name: String?): Unit {
    if (name != null)
         println("Hello ${name}")
    else
         println("Hi there!")
    // `return Unit` 이나 `return` 은 선택적이다.
}
```

``Unit`` 반환형 선언 또한 선택적이다. 위의 코드는 아래의 코드와 동등(Equivalent)하다.
```
fun printHello(name: String?) { ... }
```

## 표현식이 하나인 함수(Single-Expression functions)
함수가 하나의 표현식을 반환하는 경우, 중괄호({})는 생략될 수 있고 함수 몸체(body)는 **=** 심볼 뒤에 명시된다.
```
fun double(x: Int): Int = x * 2
```

컴파일러가 반환형을 유추할 수 있는 경우에 명시적으로 반환형을 선언하는 것은 선택적이다.
```
fun double(x: Int) = x * 2
```

## 명시적 반환형(Explicit return types)
``Unit``을 반환하지 않는 경우에는 블록 몸체(block body)가 있는 함수는 항상 반환형이 명시적으로 지정해야 한다. ([``Unit``을 반환하는 경우는 선택적](https://github.com/MrKwon/Kotlin/wiki/Functions/_edit#unit-%EB%B0%98%ED%99%98-%ED%95%A8%EC%88%98)) Kotlin은 블록 몸체들을 가진 함수들에 대하여 반환형 추론을 하지 않는다. 왜냐하면 이러한 함수들은 몸체에서 복잡한 제어 흐름(control flow)을 가질 것이고 반환형에 대한 가독성이 떨어진다. (때때로 컴파일러에게 까지도 가독성이 떨어진다.)

## 가변인자(Variable number of arguments (Varargs))
일반적으로 마지막에 위치하는 함수의 가변 매개변수는 ``vararg`` 한정자로 표시한다.
```
fun <T> asList(varag ts: T): List<T> {
    val result = ArrayList<T>()
    for (t in ts) // ts 는 배열
        result.add(t)
    return result
}
```
이렇게 하면 여러개의 전달인자를 함수로 전달하는 것이 가능하다.
```
val list = asList(1, 2, 3)
```

함수 안에서 ``T``형의 ``varag``매개변수는 ``T``의 배열로 불 수 있다. i.e. 위의 예시에 있는 ``ts`` 변수는 ``Array<out T>``형을 가지고 있다.<br>
<br>
하나의 매개변수에만 ``vararg``를 사용할 수 있다. ``vararg``매개변수가 매개변수들 중에서(in the list) 마지막에 있지 않다면, 뒤따라 나오는 매개변수의 값들은 이름 매개변수 구문을 통해 전달할 수 있다. 혹은 매개변수가 함수형이라면 괄호 안에서 람다를 전달한다.
``vararg``함수를 호출할 때 전달인자를 하나씩 전달할 수 있다. e.g. ``asList(1, 2, 3)`` 혹은 이미 배열이 하나 있는 경우에 그것들을 함수에 전달하는 경우는 **spread** 연산자를 사용한다. (배열 앞에 ``*``를 붙임)
```
val a = arrayOf(1, 2, 3)
val lsit = asList(-1, 0, *a, 4)
```

## 중위 표기법 (Infix notation)
infix 키워드가 있는 함수는 호출시에 ``.`` 을 생략하고 괄호를 생략하여 중위 표기법으로 호출할 수 있다. Infix 함수는 다음 조건을 만족해야 한다.

* 멤버 함수이거나 [확장 함수]()여야 한다.
* 하나의 매개변수만 가져야 한다.
* 매개변수는 [가변 인자]()와 [디폴트 값]()을 가질 수 없다.

```
infix fun Int.shl(x: Int): Int { ... }

// 중위 표기법을 이용하여 함수를 호출
1 shl 2

// 위와 동일
1.shl(2)
```
</div>

> 중위 함수 호출은 산술 연산자(arithmetic operator), 형 캐스트(type cast), `rangeTo` 연산자보다 낮은 우선순위를 가지고 있다.
> 아래의 표현식들은 서로 동등하다.
> * `1 shl 2 + 3` 과 `1 shl (2 + 3)`
> * `0 until n * 2` 와 `0 until (n * 2)`
> * `xs union ys as Set<*>` 과 `xs union (ys as Set<*>)`
>
> 반면, 중위 함수 호출의 우선순위는 논리 연산자(boolean operator) `&&` 와 ``||``, `is` 와 ``in`` 그리고 몇몇 연산자들 보다 높다.
> 이 표현식들 또한 서로 동등하다.
> * `a && b xor c` 와 `a && (b xor c)`
> * `a xor b in c` 와 `(a xor b) in c`
> 
> 완전한 연산자 우선순위 계층 구조는(operators precedence hierarchy)는 [문법 레퍼런스]()에 있다.

중위 함수들은 receiver와 매개변수를 둘 다 명시해야 한다. 중위 표현식을 이용하여 현재의 receiver에서 메소드를 호출할 때, 다른 일반적인 메소드 호출과 다르게 ``this``를 명시적으로 사용해야 한다. (생략할 수 없다.) 이는 모호하지 않은 파싱(parsing)을 보장하기 위해 필요하다.
```
class MyStringCollection {
    infix fun add(s: String) { ... }

    fun build() {
        this add "abc" // Correct
        add("abc") // Correct
        add "abc" // Incorrect: receiver가 지정되어야 한다.
    }
}
```

## 함수 범위/영역 (Function Scope)
Kotlin에서 함수들은 파일의 최상위 레벨(top level)에서 선언될 수 있다. 즉 Java, C#이나 Scala와 같은 언어처럼 함수를 담기 위한 클래스를 생성할 필요가 없다. 최상위 레벨 함수 외에도, Kotlin에서 지역 함수, 멤버 함수, 확장 함수도 선언할 수 있다.

### 지역 함수(Local Functions)
Kotlin은 다른 함수 내부에 있는 함수인 지역 함수를 지원한다.
```
fun dfs(graph: Graph) {
    fun dfs(current: Vertex, visited: Set<Vertex>) {
        if(!visited.add(current)) return
        for (v in current.neighbors)
            dfs(v, visited)
    }

    dfs(graph.vertices[0], HashSet())
}
```

지역 함수는 그 함수를 감싸고 있는 외부 함수의 지역 변수에 접근할 수 있다. 위의 경우에서 *visited*는 지역변수가 될 수 있다.
```
fun dfs(graph: Graph) {
    val visited = HashSet<Vertex>()
    fun dfs(current: Vertex) {
        if (!visited.add(current)) return
        for (v in current.neighbors)
            dfs(v)
    }

    dfs(graph.vertices[0])
}
```
### 멤버 함수(Member Functions)
멤버 함수는 클래스나 객체 안에 정의된 함수이다.
```
class Sample() {
    fun foo() { print("Foo") }
}
```

멤버 함수는 점 표기법(dot notation)으로 호출할 수 있다.
```
Sample().foo() // Sample 클래스의 인스턴스를 생성하고 함수 foo를 호출
```

클래스(class)와 멤버 오버라이딩(overriding member)에 대한 정보는 [클래스]()와 [상속]()을 보세요.

## 제네릭 함수(Generic Functions)
함수는 함수 이름 앞에 ``<>``을 이용하여 표기한 제네릭 매개변수를 가질 수 있다.
```
fun <T> singletonList(item: T): List<T> { ... }
```

## 인라인 함수(Inline Functions)
인라인 함수의 설명은 [여기]()에 있다.

## 확장 함수(Extension Functions)
확장 함수의 설명은 [여기]()에 있다.

## 고차 함수와 람다(Higher-Order Functions and Lambdas)
고차 함수와 람다는 [여기]()에 있다.

## 꼬리 재귀 함수(Tail Recursive Functions)
Kotlin 은 함수형 프로그래밍의 스타일로 알려진 [꼬리 재귀(tail recursion)](https://en.wikipedia.org/wiki/Tail_call)을 지원한다. 이것은 일반적으로 반복문을 이용한 몇몇 알고리즘을 스택 오버플로우의 위험없이 재귀 함수를 쓸 수 있도록 한다. ``tailrec`` 한정자가 있고 요구되는 형식을 갖춘 함수의 경우 컴파일러가 루프로 만든 버전보다 빠르고 효율적이도록 재귀에 최적화 해준다.
```
val eps = 1E-10 

tailrec fun findFixPoint(x: Double = 1.0): Double
        = if (Math.abs(x - Math.cos(x)) < eps) x else findFixPoint(Math.cos(x))
```
이 코드는 수학적 상수(mathematical constant)인 코사인의 부동점(fixpoint)를 계산한다. 이는 단순히 ``Math.cos``를 1.0에서 시작하여 결과가 더 이상 변하지 않고 ``eps``정확도로 결과가 0.7390851332151611가 나올 때까지 반복적으로 호출한다. 결과 코드는 아래의 전통적인 스타일의 코드와 동등하다.
```
val eps = 1E-10 // "good enough", could be 10^-15

private fun findFixPoint(): Double {
    var x = 1.0
    while (true) {
        val y = Math.cos(x)
        if (Math.abs(x - y) < eps) return x
        x = Math.cos(x)
    }
}
```

``tailrec`` 한정자를 가지기 위해서는 함수가 수행한 마지막 연산이 반드시 자기 자신을 호출해야 한다. 재귀 호출 이후에 코드가 더 많을 때와 try/catch/finally 블록이 있을 때 꼬리 재귀를 사용할 수 없다.
현재 꼬리 재귀는 JVM 백엔드에서만 지원된다.
