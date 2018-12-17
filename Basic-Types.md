Kotlin에서 모든 것은 객체이다. 즉 멤버 함수와 프로퍼티를 어떤 변수에 대해서도 호출할 수 있다. 몇몇 자료형들은 특별한 내부 표현을 가질 수 있다. 예를 들어 수(numbers), 문자(characters), 블리언(boolean)은 런타임에 기본 값(primitive value)들로 표현될 수 있다. 하지만 사용자들에게는 평범한 클래스로 보인다. 이 섹션에서는 Kotlin에서 사용되는 기본 자료형(numbers, characters, booleans, arrays, and strings)에 대해 설명할 것이다.

### 수(Numbers)
Kotlin은 Java 와 유사한 방법으로 수(numbers)를 다루지만 정확이 같지는 않다. 예를 들어, 수를 위한 암시적 확장 전환이 존재하지 않고 경우에 따라 리터럴(literal)이 조금씩 다르다.
Kotlin은 숫자를 표현하는 아래의 내장 타입들을 제공한다.(이건 Java와 비슷하다.)
| **Type** | **Bit width** |
|---|---|
|Double|64|
|Float|32|
|Long|64|
|Int|32|
|Short|16|
|Byte|8|

Kotlin에서 문자는 숫자가 아니라는 것을 알고 있어야 한다. (아스키 코드 이야기인가?!)

#### 리터럴 상수(Literal Constants)
내장된 값들을 위한 리터럴 상수의 종류들은 아래와 같다
* 10진수 : ``123`` / Long은 대문자 ``L``로 태그 : ``123L``
* 16진수 : ``0x0F``
* 2진수 : ``0b00001011``

주의: 8진수 리터럴은 지원하지 않는다.

Kotlin은 소숫점 숫자들에 대한 전통적인 노테이션도 지원한다
* 디폴트로써 Double : ``123.5``, ``123.5e10``
* Float는 ``f``나 ``F``로 태그 : ``123.5f``

#### 수 리터럴에서의 ``_``(Underscores in numeric literals, 1.1 버전 이후)
상수를 읽기 쉽게 하기 위해 언더스코어(_)를 사용할 수 있다.
```
val oneMillion = 1_000_000
val creditCardNumber = 1234_5678_9012_3456L
val socialSecurityNumber = 999_99_9999L
val hexBytes = 0xFF_EC_DE_5E
val bytes = 0b11010010_01101001_10010100_10010010
```

#### 표시(? Representation)
Java 플랫폼에서 숫자들은 nullable 수 참조(e.g. ``Int?``)가 필요하거나 제네릭이 포함됨에도 불구하고 물리적으로 JVM 기본 타입으로 저장된다. 후자의 경우 숫자는 박싱된다.

숫자들을 박싱하는 것은 identity를 유지해주지 않는다는 것을 알아야 한다.
```
val a: Int = 10000
println(a === a) // Prints 'true'
val boxedA: Int? = a
val anotherBoxedA: Int? = a
println(boxedA === anotherBoxedA) // !!!Prints 'false'!!!
```

반면 다음은 동등성을 보존한다.
```
val a: Int = 10000
println(a == a) // Prints 'true'
val boxedA: Int? = a
val anotherBoxedA: Int? = a
println(boxedA == anotherBoxedA) // Prints 'true'
```

#### 명시적 형변환(Explicit Conversions)
다른 representation들 때문에 작은 자료형들은 큰 자료형들의 하위 자료형이 아니다. 만약 그렇다면 아래의 정렬(sort)에서 문제가 생길 것이다.
```
// 가상의 코드임, 컴파일 안될꺼임:
val a: Int? = 1 // 박싱된 Int (java.lang.Integer)
val b: Long? = a // 묵시적 형변환이 Long을 박싱 (java.lang.Long)
print(b == a) // 놀랍지! 이건 "false" 를 출력한다. Long's equals()가 Long인지 아닌지 체크해 준다.
```

동등성이 