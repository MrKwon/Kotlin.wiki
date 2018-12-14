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

## Backing Fields
Kotlin 클래스에서 직접적으로 필드를 선언할 수 없다. 