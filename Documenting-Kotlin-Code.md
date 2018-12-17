Kotlin code 문서에 사용되는 (Java의 JavaDoc과 동등한) 언어를 KDoc이라고 한다. 기본적으로 KDoc은 Kotlin의 지정 구문을 지원하도록 확장된 블록태그와 인라인 마크업을 위한 마크다운를 위한 JavaDoc의 문법을 포함하고 있다.

### 도큐먼테이션 생성(Generating the Documentation)
Kotlin의 도큐먼테이션 생성 툴은 (Dokka)[] 라고 부른다. 사용에 대한 지시사항은 (Dokka README)[]를 보면 된다.

Dokka는 Gradle, Maven, Ant 플러그인이 있고 빌드 프로세스의 도큐먼테이션 생성을 통합할 수 있다.

### KDoc 문법
JavaDoc과 비슷하게 KDoc의 코멘트는 ``/**``로 시작하고 ``*/``로 끝이 난다. 코멘트의 모든 라인은 코멘트의 내용의 일부로 간주되지 않는 별표(*)로 시작한다.

관례에 따라 도큐먼테이션 텍스트의 첫번째 문단(첫번째 비어있는 줄까지의 블록)은 구성 요소에 대한 요약이고 뒤따르는 텍스트는 상세한 서술이다.

모든 블록 태그는 새로운 줄에서 시작되고 ``@``문자로 시작된다.

다음은 KDoc을 사용한 클래스의 예시이다.
```
/**
 * A group of *members*.
 *
 * This class has no useful logic; it's just a documentation example.
 *
 * @param T the type of a member in this group.
 * @property name the name of this group.
 * @constructor Creates an empty group.
 */
class Group<T>(val name: String) {
    /**
     * Adds a [member] to this group.
     * @return the new size of the group.
     */
    fun add(member: T): Int { ... }
}
```

### 블록 태그
현재 KDoc은 다음의 블록 태그들을 지원하고 있다.

#### @param <name>
함수의 매개변수 값 혹은 클래스, 프로퍼티 혹은 함수의 형식 매개 변수를 문서화한다. 설명으로부터 매개변수 이름을 분리하는 것이 좋다. 선호에 따라 매개변수의 이름을 대괄호 안에 넣을 수도 있다. 다음은 동등한 두 문법이다.

@param name description
@param[name] description

#### @return
함수의 반환값을 문서화한다.

#### @constructor
클래스의 기본 생성자(primary constructor)를 문서화한다.

#### @reciever
확장 함수의 리시버를 문서화한다.

#### @property <name>
특정한 이름을 가진 클래스의 프로퍼티를 문서화한다. 이 태그는 기본 생성자 안에서 선언된 프로퍼티들을 문서화하는데 사용된다. 여기서 프로퍼티 정의 앞에 직접 도큐멘테이션 코멘트를 넣는 것은 어색하다.

#### @throws <class>, @exception <class>
메서드에 의해 발생하는 예외를 문서화한다. Kotlin은 예외 확인을 하지 않기 때문에 가능한 모든 예외가 문서화 될 것이라고 할 수 없지만, 이 태그는 클래스의 유저들에게 유용한 정보를 제공할 때 사용할 수 있다.

#### @sample <identifier>
원소(element)가 어떻게 사용될 수 있는지에 대한 예시를 보여주기 위해 현재 원소에 대한 도큐먼테이션에 지정된 정규화된 이름을 함수 몸체에 포함한다.

#### @see <identifier>

#### @author

#### @since

#### @suppress