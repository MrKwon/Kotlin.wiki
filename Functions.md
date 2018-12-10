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

오버라이딩(overriding methods) 메소드는 항상 기본 메소드와 동일한 기본 매개변수 값을 사용한다.