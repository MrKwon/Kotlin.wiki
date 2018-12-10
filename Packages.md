소스 파일은 패키지 정의와 함께 시작한다.
```
package foo.bar

fun baz() {...}
class Goo {...}
```

소스 파일의 모든 컨텐츠(클래스들과 함수들)들은 패키지 정의에 의해 해당 파일에 포함된다. 위의 예시에서 ``baz()``의 full name은 ``foo.bar.baz``이고, ``Goo``의 full name은 ``foo.bar.Goo``이다.

만약 패키지가 명시되지 않았다면, 한 파일의 컨텐츠는 이름을 가지지 않는 "기본(default)" 패키지에 속하게 된다.

## 기본 임포트들(Default Imports)
많은 패키지들이 모든 Kotlin 파일에 기본으로 임포트 된다. ( 다음은 Kotlin에서 제공하는 원문 링크들 )

- [kotlin.*](/api/latest/jvm/stdlib/kotlin/index.html)
- [kotlin.annotation.*](/api/latest/jvm/stdlib/kotlin.annotation/index.html)
- [kotlin.collections.*](/api/latest/jvm/stdlib/kotlin.collections/index.html)
- [kotlin.comparisons.*](/api/latest/jvm/stdlib/kotlin.comparisons/index.html)  (since 1.1)
- [kotlin.io.*](/api/latest/jvm/stdlib/kotlin.io/index.html)
- [kotlin.ranges.*](/api/latest/jvm/stdlib/kotlin.ranges/index.html)
- [kotlin.sequences.*](/api/latest/jvm/stdlib/kotlin.sequences/index.html)
- [kotlin.text.*](/api/latest/jvm/stdlib/kotlin.text/index.html)

추가적인 패키지들은 타겟 플랫폼에 의존하여 임포트 된다.

- JVM:
  - java.lang.*
  - [kotlin.jvm.*](/api/latest/jvm/stdlib/kotlin.jvm/index.html)

- JS:    
  - [kotlin.js.*](/api/latest/jvm/stdlib/kotlin.js/index.html)

## 임포트(Imports)
기본 임포트들과 분리하여, 각 파일은 아마도 각각의 임포트에 대한 지시를 포함하고 있을 것이다. 문법에서 설명되어 있는 임포트를 위한 구문이다.

하나의 이름(a single name)으로 임포트 할 수 있다. e.g.
```
import foo.Bar // Bar은 이제 조건 없이 접근할 수 있다.
```
혹은 한 스코프 내에 모든 컨텐츠들(패키지, 클래스, 객체 등등)을 접근 가능하게 임포트 할 수 있다.
```
import foo.* // 'foo'에 있는 모든 것들이 접근 가능해진다.
```

만약 이름 충돌이 있다면 우리는 ``as`` 키워드를 사용하여 충돌이 발생하는 엔티티를 지역적으로 이름을 재설정하여 모호성을 없앨 수 있습니다.
```
import foo.Bar // Bar에 접근 가능
import bar.Bar as bBar // bBar은 'bar.Bar'이다. 이름 충돌 때문에 재설정한 이름
```

``import`` 키워드는 클래스들을 임포트하는데 제한을 두지 않는다. 다른 정의들 또한 ``import``키워드를 이용하여 임포트 할 수 있다.

  * top-level functions and properties;
  * functions and properties declared in [object declarations](object-declarations.html#object-declarations);
  * [enum constants](enum-classes.html).

Java와 다르게 Kotlin은 ["import static"](https://docs.oracle.com/javase/8/docs/technotes/guides/language/static-import.html) 구문을 따로 가지고 있지 않다. 모든 import 선언은 일반적인 ``import`` 키워드를 사용한다.

## Top-level 선언의 범위(Visibilty)
만약 top-level의 선언이 ``private``로 표기되어 있다면 선언된 파일에 대해서만 ``private``이다. ([Visibility Modifiers](https://kotlinlang.org/docs/reference/visibility-modifiers.html) 보기)