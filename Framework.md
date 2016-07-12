### 프레임워크

#### Spring Framework 개요
 * Lightweight Container Architecture
 * IoC(Inversion of Controll) 
   * Dependency Injection

##### Hello World Example

`Hello.java`
```java
public interface Hello {
    void sayHello(String message);
}
```

`HelloImpl.java`
```java
@Component
public class HelloImpl implements Hello {

    @Override
    public void sayHello(String message) {
        System.out.println("Hello " + message);
    }
}
```

`HelloTest.java`
```java
@ContextConfiguration(locations = "classpath:app-context-test.xml")
@RunWith(SpringJUnit4ClassRunner.class)
public class HelloTest {

    @Resource
    Hello hello;

    @Test
    public void sayHello() {
        hello.sayHello("World");
    }
}
```

`src/test/resources/META-INF/app-context-test.xml`
```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xmlns:context="http://www.springframework.org/schema/context"
	xmlns:tx="http://www.springframework.org/schema/tx"
	xmlns:mvc="http://www.springframework.org/schema/mvc"
    xmlns:aop="http://www.springframework.org/schema/aop"
	xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
	http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context.xsd
	http://www.springframework.org/schema/mvc http://www.springframework.org/schema/mvc/spring-mvc.xsd
    http://www.springframework.org/schema/aop http://www.springframework.org/schema/aop/spring-aop-3.2.xsd
	http://www.springframework.org/schema/tx http://www.springframework.org/schema/tx/spring-tx-3.1.xsd">
    
    <!-- Root Context: defines shared resources visible to all other web components -->
    <context:component-scan base-package="kyun" use-default-filters="false">
        <context:include-filter type="annotation" expression="org.springframework.stereotype.Component" />
        <context:include-filter type="annotation" expression="org.springframework.stereotype.Repository" />
        <context:include-filter type="annotation" expression="org.springframework.stereotype.Service" />
    </context:component-scan>

</beans>
```

#### Spring Web MVC
 `The request processing workflow in Spring Web MVC (high level)`
![](image/spring_mvc.png)
사진출처: http://docs.spring.io/spring/docs/current/spring-framework-reference/html/mvc.html

#####  MVC Architecture
![](image/mvc.png)

##### Spring 환경설정

`src/main/resources/META-INF/spring/app-context-test.xml`
```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xmlns:context="http://www.springframework.org/schema/context"
	xmlns:tx="http://www.springframework.org/schema/tx"
	xmlns:mvc="http://www.springframework.org/schema/mvc"
    xmlns:aop="http://www.springframework.org/schema/aop"
	xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
	http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context.xsd
	http://www.springframework.org/schema/mvc http://www.springframework.org/schema/mvc/spring-mvc.xsd
    http://www.springframework.org/schema/aop http://www.springframework.org/schema/aop/spring-aop-3.2.xsd
	http://www.springframework.org/schema/tx http://www.springframework.org/schema/tx/spring-tx-3.1.xsd">
    
    <!-- Root Context: defines shared resources visible to all other web components -->
    <context:component-scan base-package="kyun" use-default-filters="false">
        <context:include-filter type="annotation" expression="org.springframework.stereotype.Component" />
        <context:include-filter type="annotation" expression="org.springframework.stereotype.Repository" />
        <context:include-filter type="annotation" expression="org.springframework.stereotype.Service" />
    </context:component-scan>

	<bean class="org.springframework.beans.factory.config.PropertyPlaceholderConfigurer">
        <property name="locations">
            <value>classpath:META-INF/properties/datasource.properties</value>
        </property>
    </bean>

    <import resource="classpath:META-INF/datasource/datasource-context.xml" />
    <import resource="classpath:META-INF/datasource/datasource-transaction.xml" />
    <import resource="classpath:META-INF/mybatis/mybatis-context.xml" />
    
</beans>
```
##### Controller

```java
@Controller
public class HelloController {

    @Resource
    Hello hello;

    @RequestMapping("/hello")
    public String hello(Model model) {
        model.addAttribute("message", "Hello World!");
        return "helloWorld";
    }

    @RequestMapping("/hello/sayHello")
    public void sayHello() {
        hello.sayHello("World");
    }
}
```

#### REST API 
  * REST 개요 
  * JSON 을 이용한 요청/응답
