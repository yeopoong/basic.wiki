### JUnit

#### JUnit Checklist
* Initialize
* Wrte test cases
* Write a test suite
* Execute test suite

#### JUnit을 이용한 단위테스트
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