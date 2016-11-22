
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

컴포넌트 스캔을 위해서 `WebConfig` 클래스의 ComponentScan 패키지에 다음을 추가한다.

`WebConfig.java`
```java
@ComponentScan(basePackages = { "kyun.framework.hello" })
```


---


### Spring Web MVC

#### The request processing workflow in Spring Web MVC (high level)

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
@ComponentScan(basePackages = { "kyun.framework.team.controller, kyun.framework.hello" })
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
            <scope>provided</scope>
        </dependency>
        
        <!-- JSTL -->
        <dependency>
            <groupId>jstl</groupId>
            <artifactId>jstl</artifactId>
            <version>1.2</version>
        </dependency>
```


#### Tomcat Deploy & Test

* http://mirror.navercorp.com/apache/tomcat/tomcat-8/v8.0.36/bin/apache-tomcat-8.0.36-windows-x64.zip

* 다운로드 받은 파일을 적당한 디렉토리에 압축을 푼다.  

* Eclipse Servers 뷰에서 New > Servers 를 클릭한다.

* `Apache > Tomcat v8.0 Server` 를 선택하고 `Next` 를 클릭한다.
![](image/tomcat_install1.png)

* `Tomcat installation directory` 를 선택하고 `Next` 를 클릭한다.
![](image/tomcat_install2.png)

* `basic` 어플리케이션을 Add하고 `Finish` 를 클릭한다.
![](image/tomcat_install3.png)


##### 테스트 

> http://localhost:8080/basic/hello

> http://localhost:8080/basic/hello/sayHello?message=World


---


### REST API 

#### REST 개요 

> REST는 웹의 창시자(HTTP) 중의 한 사람인 Roy Fielding의 2000년 논문에 의해서 소개되었다. 
현재의 아키텍쳐가 웹의 본래 설계의 우수성을 많이 사용하지 못하고 있다고 판단했기 때문에, 
웹의 장점을 최대한 활용할 수 있는 네트워크 기반의 아키텍쳐를 소개했는데 그것이 바로 Representational safe transfer (REST)이다.

#### REST 기본요소
* 리소스  
REST는 리소스 지향 아키텍쳐 스타일이라는 정의 답게 모든 것을 리소스 즉 명사로 표현을 하며, 각 세부 리소스에는 id를 붙인다.

  > http://localhost:8080/basic/api/team/1

* 메서드   

Method | CRUD | Idempotent
------ | ---- | ----------
POST | Create | No
GET | Select | Yes
PUT | Update | Yes
DELETE | Delete | Yes

* 메세지  
요청/응답 데이터

```json
[{"id":1,"teamName":"basic","rating":5}]
```


#### JSON 을 이용한 요청/응답

`RestConfig.java`
```java
@Configuration
@EnableWebMvc
@ComponentScan(basePackages = { "kyun.framework.team.controller" }, useDefaultFilters = false, includeFilters = {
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

`TeamService.java`
```java
public interface TeamService {
    public void addTeam(Team team);
    public void updateTeam(Team team);
    public Team getTeam(int id);
    public void deleteTeam(int id);
    public List<Team> getTeams();
}
```

`TeamService.java`
```java
@Service
@Transactional
public class TeamServiceImpl implements TeamService {

    @Autowired
    private TeamDao teamDao;

    @Override
    public void addTeam(Team team) {
        teamDao.addTeam(team);
    }

    @Override
    public void updateTeam(Team team) {
        teamDao.updateTeam(team);
    }

    @Override
    public Team getTeam(int id) {
        return teamDao.getTeam(id);
    }

    @Override
    public void deleteTeam(int id) {
        teamDao.deleteTeam(id);
    }

    @Override
    public List<Team> getTeams() {
        return teamDao.getTeams();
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
    
    @RequestMapping(value = "/add", method = RequestMethod.POST)
	@ResponseBody
    public String addTeam(@RequestBody Team team) {

        teamService.addTeam(team);

        return "OK"; 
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

#### JSON 사용을 위한 라이브러리 의존성 추가 

`pom.xml`
```xml
        <!-- JSON -->
        <dependency>
			<groupId>com.fasterxml.jackson.core</groupId>
			<artifactId>jackson-databind</artifactId>
			<version>2.5.1</version>
		</dependency>
```

#### REST Test

##### Postman 설치 

다음의 크롬 웹스토어에서 `Postman` 을 찾아 설치한다.  
https://chrome.google.com/webstore/category/apps?utm_source=chrome-ntp-icon

![](image/postman.png)

크롬앱에서 Postman을 실행하고 다음과 같이 테스트를 수행한다.  
* Method: POST 선택  
* URL: http://localhost:8080/basic/api/team/add  
* Body 탭에서 `raw` 타입을 선택하고 `JSON` 포멧으로 변경한다.
* 다음과 같이 요청 메세지를 입력한다.
```
{
"teamName":"basic",
"rating":5
}
```

![](image/postman_test.png)

* `Send` 버튼을 누르면 요청이 전송되고 다음과 같이 "OK" 응답이 돌아오면 정상 처리된 것이다.

![](image/postman_test_ok.png)

* 다음 URL을 호출하여 정상 응답을 확인한다. 

> http://localhost:8080/basic/api/team/list

```json
[{"id":1,"teamName":"basic","rating":5}]
```