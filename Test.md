### JUnit

#### JUnit을 이용한 단위테스트

프로젝트에서 JUnit을 사용하기 위해서 다음과 같이 `junit` 의존성을 추가한다.
```xml
    <dependencies>
        <!-- UnitTest -->
        <dependency>
            <groupId>junit</groupId>
            <artifactId>junit</artifactId>
            <version>4.12</version>
        </dependency>
    </dependencies>
```

`src/test/java` 에서 다음과 같이 테스트 클래스를 작성한다.  
`ArrayListTest.java`
```java
@FixMethodOrder(MethodSorters.NAME_ASCENDING)
public class ArrayListTest {

    static List list;

    @BeforeClass
    public static void setUp() {
        list = new ArrayList();
        list.add("init");
    }

    @Test
    public void add() {
        list.add("add");
        Assert.assertEquals(2, list.getSize());
    }

    @Test
    public void get() {
        Assert.assertEquals("init", list.get(0));
    }

    @Test
    public void getSize() {
        Assert.assertEquals(2, list.getSize());
    }

    @Test
    public void remove() {
        list.remove(1);
        Assert.assertEquals(1, list.getSize());
    }

    @Test
    public void update() {
        list.update(0, "updated");
        Assert.assertEquals("updated", list.get(0));
    }
}
```

Run > Run > JUnit Test 를 클릭하여 실해한다.  
다음과 같이 모든 테스트 메서드가 성공할 때까지 인터페이스의 기능을 구현한다.  

![](image/junit.png)
