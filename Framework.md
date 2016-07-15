
### Spring Framework 개요
 * Lightweight Container Architecture
 * IoC(Inversion of Controll) 
   * Dependency Injection

---

### Hello World Example

`Hello.java`
```java
public interface Hello {
    String sayHello(String message);
}
```

`HelloImpl.java`
```java
@Component
public class HelloImpl implements Hello {

    @Override
    public String sayHello(String message) {
        return "Hello " + message;
    }
}
```

`HelloTest.java`
```java
@ContextConfiguration(classes = DbConfig.class)
@RunWith(SpringJUnit4ClassRunner.class)
public class HelloTest {

    @Resource
    Hello hello;

    @Test
    public void sayHello() {
        String message = hello.sayHello("World");
        assertEquals("Hello World", message);
    }
}
```

컴포넌트 스캔을 위해서 `DbConfig` 클래스의 ComponentScan 패키지에 다음을 추가한다.

`DbConfig.java`
```java
@ComponentScan(basePackages = { "nhn.framework.team, nhn.framework.hello" })
```

---

### Spring Web MVC
 `The request processing workflow in Spring Web MVC (high level)`
![](image/spring_mvc.png)
사진출처: http://docs.spring.io/spring/docs/current/spring-framework-reference/html/mvc.html

###  MVC Architecture
![](image/mvc.png)

---

### Hello Web Application

#### Controller

`HelloController.java`
```java
@Controller
public class HelloController {

    @Resource
    Hello hello;

    @RequestMapping("/hello")
    public String hello(Model model) {
        model.addAttribute("message", "Hello World!");
        return "hello";
    }

    @RequestMapping("/hello/sayHello")
    @ResponseBody
    public String sayHello(String message) {
        return hello.sayHello(message);
    }
}
```

#### JSP

`hello.jsp`
```jsp
<?xml version="1.0" encoding="UTF-8" ?>
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html>
<head>
    <title>Hello</title>
</head>
<body>
<H1>${message}</H1>
</body>
</html>
```

#### WEB Application Configuration 클래스

`WebConfig.java`
```java
@EnableWebMvc
@Configuration
@ComponentScan(basePackages = { "kyun.framework.hello" })
public class WebConfig extends WebMvcConfigurerAdapter {

    @Override
    public void addViewControllers(org.springframework.web.servlet.config.annotation.ViewControllerRegistry registry) {
        registry.addViewController("/").setViewName("home");
        registry.addViewController("/index").setViewName("home");
    }

    @Override
    public void addResourceHandlers(ResourceHandlerRegistry registry) {
        registry.addResourceHandler("/resources/*").addResourceLocations("/resources/");
    }

    @Override
    public void configureDefaultServletHandling(DefaultServletHandlerConfigurer configurer) {
        configurer.enable();
    }

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        LocaleChangeInterceptor localeChangeInterceptor = new LocaleChangeInterceptor();
        localeChangeInterceptor.setParamName("lang");
        registry.addInterceptor(localeChangeInterceptor);
    }

    @Bean
    public LocaleResolver localResolver() {
        CookieLocaleResolver cookieLocaleResolver = new CookieLocaleResolver();
        cookieLocaleResolver.setDefaultLocale(StringUtils.parseLocaleString("en"));

        return cookieLocaleResolver;
    }

    @Bean
    public UrlBasedViewResolver setupViewResolver() {
        UrlBasedViewResolver resolver = new UrlBasedViewResolver();
        resolver.setPrefix("/WEB-INF/views/");
        resolver.setSuffix(".jsp");
        resolver.setViewClass(JstlView.class);
        return resolver;
    }
}
```

`WebInitializer.java`
```java
public class WebInitializer extends AbstractAnnotationConfigDispatcherServletInitializer {

    @Override
    protected Class<?>[] getRootConfigClasses() {
        return new Class[] { DbConfig.class };
    }

    @Override
    protected Class<?>[] getServletConfigClasses() {
        return new Class[] { WebConfig.class };
    }

    @Override
    protected String[] getServletMappings() {
        return new String[] { "/" };
    }

}
```

#### Spring Web MVC 사용을 위한 라이브러리 의존성 추가 

`pom.xml`
```xml
        <!-- Spring Web MVC -->
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-webmvc</artifactId>
            <version>4.2.2.RELEASE</version>
        </dependency>

        <!-- Servlet -->
        <dependency>
            <groupId>javax.servlet</groupId>
            <artifactId>javax.servlet-api</artifactId>
            <version>3.0.1</version>
            <scope>compile</scope>
        </dependency>
        
        <!-- JSTL -->
        <dependency>
            <groupId>jstl</groupId>
            <artifactId>jstl</artifactId>
            <version>1.2</version>
        </dependency>
```


#### Tomcat Deploy & Test

##### Tomcat 설치

##### WAR 배포

##### 테스트 

> http://localhost:8080/nhn/hello

> http://localhost:8080/nhn/hello/sayHello?message=World


---

#### REST API 

##### REST 개요 

##### JSON 을 이용한 요청/응답

`RestConfig.java`
```java
@Configuration
@EnableWebMvc
@ComponentScan(basePackages = { "kyun.framework.team.controller.api" }, useDefaultFilters = false, includeFilters = {
        @Filter(Controller.class) })
public class RestConfig extends WebMvcConfigurerAdapter {

    public void configureMessageConverters(List<HttpMessageConverter<?>> converters) {
        converters.add(mappingJackson2HttpMessageConverter());
    }

    public MappingJackson2HttpMessageConverter mappingJackson2HttpMessageConverter() {
        MappingJackson2HttpMessageConverter converter = new MappingJackson2HttpMessageConverter();

        return converter;
    }
}
```

`TeamRestController.java`
```java
@Controller
@RequestMapping(value = "/api/team")
public class TeamRestController {

	@Autowired
	TeamService teamService;
	
    @RequestMapping(value = "/list", method = RequestMethod.GET)
	@ResponseBody
	public List<Team> getTeams(){
		List<Team> teams = teamService.getTeams();
		
		return teams;
	}
}
```

다음과 같이 `getServletConfigClasses()` 에 `RestConfig.class`를 추가한다.  
`WebInitializer.java`
```java
    @Override
    protected Class<?>[] getServletConfigClasses() {
        return new Class[] { WebConfig.class, RestConfig.class };
    }
}
```