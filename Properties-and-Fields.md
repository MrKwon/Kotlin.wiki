## 프로퍼티 선언(Declaring Properties)
Kotlin의 클래스는 프로퍼티를 가질 수 있다. 프로퍼티는 ``var``키워드로 수정 가능하게 선언될 수 있고 ``val``키워드로 읽기 전용으로 선언될 수 있다.
```
class Address {
    var name: String = ...
    var street: String = ...
    var city: String = ...
    var state: String? = ...
    var zip: String = ...
}
```

프로퍼티를 사용하기 위해서 Java의 필드(field)처럼 간단하게 이름을 이용하면 된다.
```
fun copyAddress(address: Address): Address {
    val result = Address() // 생성자, Kotlin에는 new 키워드가 없다.
    result.name = address.name
    result.street = address.street
    // ...
    return result
}
```

## 게터와 세터(Getters and Setter)
프로퍼티를 선언하는 전체 구문은
```
// pseudo code
var <propertyName>[: <PropertyType>] [= <property_initializer>]
    [<getter>]
    [<setter>]
```
이니셜라이저(initializer)와 게터(getter), 세터(setter)는 선택적으로 선언한다. 프로퍼티 타입은 이니셜라이저에서 혹은 아래와 같이 게터의 반환형에서 추론할 수 있다면 선택적으로 선언이 가능하다.

예시:
```
var allByDefault: Int? // error: explicit initializer required, default getter and setter implied
var initialized = 1 // has type Int, default getter and setter
```

읽기전용 프로퍼티 선언의 전체 구문은 수정될 수 있는 프로퍼티 선언과 두 가지면에서 다르다. ``var``이 아닌 ``var``로 시작한다는 점과 세터를 허용하지 않는다는 점이다.
```
val simple: Int? // has type Int, default getter, must be initialized in constructor
val inferredType = 1 // has type Int and a default getter
```

프로퍼티를 위한 커스텀 접근자를 정의할 수 있다. 커스텀 게터를 정의했다면 그것은 프로퍼티에 접근할 때 매번 호출될 것이다.(이는 우리가 계산된 프로퍼티를 구현할 수 있게 해준다.) 커스텀 게터의 예시는 다음과 같다.
```
val isEmpty: Boolean
    get() = this.size == 0
```

커스텀 세터를 정의했다면 그것은 프로퍼티에 값을 할당할 때마다 호출될 것이다. 커스텀 세터의 예시는 다음과 같다
```
var stringRepresentation: String
    get() = this.toString()
    set(value) {
        setDataFromString(value) // 문자열을 파스(parse)하고 값을 다른 프로퍼티들에 할당한다.
    }
}
```

관습적으로 세터의 매개변수명은 ``value``이다 하지만 선호에 따라서 다른 이름을 사용해도 된다.

Kotlin 1.1 부터 게터로부터 프로퍼티의 형(type)을 추론할 수 있다면 프로퍼티 형을 생략할 수 있다.
```
val isEmpty get() = this.size == 0
```

게터나 세터에 접근 제한을 변경하거나 어노테이션을 넣을 경우, 기본적인 구현은 변경할 필요 없이, 몸체를 정의하지 않고 정의할 수 있다.
```
var setterVisibility: String = "abc"
    private set // 세터는 private 이고 디폴트 구현을 가지고 있다.

var setterWithAnnotation: Any? = null
    @Inject set // Inject 어노테이션을 세터에 넣음
```

## Backing Fields(백킹 필드)
Kotlin 클래스에서 직접적으로 필드를 선언할 수 없다. 그러나, 프로퍼티가 Backing field를 필요로 하는 경우 Kotlin은 Backing field들 자동적으로 제공한다. 이 Backing field는 ``field`` 식별자(identifier)를 이용해 접근자(accessor) 내부에서 참조될 수 있다.

```
var counter = 0 // 이니셜라이저가 backing field 에 직접적으로 배정
    set(value) {
        if (value >= 0) field = value
    }
```

``field`` 식별자는 프로퍼티의 접근자 안에서만 사용될 수 있다.
Backing field는 접근자 중 하나 이상의 기본적인(default) 구현을 사용하거나 사용자 정의(custom) 접근자가 Backing field에 ``field``식별자를 통해 참조할 때 프로퍼티를 위해 생성될 것이다.

예를 들어 다음 경우는 backing field가 없을 것이다.
```
val isEmpty: Boolean
    get() = this.size == 0
```

### Backing Properties(백킹 프로퍼티)
해당 "묵시적 backing file" 스키마에 맞지(fit) 않는 무언가를 하고 싶은 경우, <U>*backing property*를 가질 수 있다.(?)</U>
```
private var _table: Map<String, Int>? = null
public val table: Map<String, Int>
    get() {
        if (_table == null) {
            _table = HashMap() // 자료형 매개변수가 추론됨
        }
        return _table ?: throw AssertionError("다른 Thread에 의해 null로 설정됨")
    }
```
모든 면에서 기본 게터와 세터를 이용해 private 프로퍼티에 접근하는 것은 최적화 되어 있어 함수 호출에 오버헤드가 발생하지 않기 때문에 자바에서와 동일하다.

### Compile-Time Constants(컴파일 시간 상수)
컴파일 시간에 알려지는 값인 프로퍼티들은 ``const`` 한정자(modifier)를 이용해 *compile time constants*라고 표시할 수 있다. 이러한 프로퍼티들은 다음과 같은 요구사항을 충족시켜야 한다.
- 최상위 레벨 혹은 [객체 선언]()의 멤버 혹은 [컴패니언 객체(companion object)]()
- ``String`` 자료형 혹은 기본 자료형의 값으로 초기화
- 사용자 정의 게터 없음

이러한 프로퍼티들은 어노테이션을 사용한다
```
const val SUBSYSTEM_DEPRECATED: String = "이 하위 시스템은 중지됨"

@Deprecated(SUBSYSTEM_DEPRECATED) fun foo() {...}
```

### Late-Initialized Properties and Variables (나중에 초기화 된 프로퍼티와 변수들)
일반적으로 null 타입이 아닌 타입을 가지도록 선언된 프로퍼티는 생성자 안에서 초기화 되어야 한다. 그러나 이 방법은 꽤 자주 편리하지 않다. 예를 들어 프로퍼티들이 의존성 주입(dependency injection)이나 유닛 테스트의 setup 메서드에서 초기화 될 수 있다. 이 경우 생성자에서 null 이 아닌 이니셜라이저를 제공할 수 없지만 여전히 클래스 몸체 내부의 프로퍼티를 참조할 때는 null 검사를 피하고 싶어할 것이다.

이 경우를 다루기 위해서 ``lateinit``식별자로 프로퍼티에 표시할 수 있다.
```
public class MyTest {
    lateinit var subject: TestSubject

    @SetUp fun setup() {
        subject = TestSubject()
    }

    @Text fun test() {
        subject.method() // 직접적 참조해제
    }
}
```
식별자는 클래스 몸체(기본 생성자가 아닌, 프로퍼티가 사용자 정의 게터 혹은 세터를 가지지 않는 경우에만) 안에 선언된 ``var`` 프로퍼티에서 사용할 수 있고 Kotlin 1.2 부터는 최상위 레벨과 지역변수에 대해서도 사용할 수 있다. 프로퍼티나 변수의 자료형은 반드시 null이 아니고 원시 자료형도 아니어야 한다.

#### lateinit var 이 초기화 되었는지 확인하기(since 1.2)
``lateinit var``이 이미 초기화 되었는지 검사하기 위해 프로퍼티에 대한 참조에 ``.isInitialize``를 사용한다.
```
if (foo::bar.isInitialized) {
    println(foo.bar)
}
```

이 검사는 어휘적으로 접근할 수 있는 속성, 즉 동일한 유형이나 외부 유형 중 하나에서 선언되거나 동일한 파일의 최상위 레벨에서 선언된 속성에서만 사용할 수 있다.

### Overriding Properties(프로퍼티 오버라이딩)
[프로퍼티 오버라이딩]() 보기

### Delegated Properties(대표 프로퍼티)
대부분의 프로퍼티들은 backing field에서 단순히 읽고 쓴다. 반면 사용자 지정 게터와 세터가 있으면 프로퍼티는의 모든 동작(behaviour)들을 구현할 수 있다. 사이의 어딘가에 프로퍼티가 어떻게 작동하는지에 대한 특정한 공통적인 패턴이 있다. 몇몇 예시가 있는데 lazy values, reading from a map by a given key, accessing a database, notifying listener on access 등이 있다.

이러한 동작들은 [*대표 프로퍼티*]()를 이용하여 라이브러리로 구현되어 있다.