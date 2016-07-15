### JDBC(Java Database Connectivity)

---

### How to JDBC Programming 
 1. JDBC Driver Loading 
 2. Get DB Connection 
 3. Create Statement
 3. Execute Statement
 3. Close Resource

```java
package kyun.jdbc;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;

public class JdbcTest {
	
	public static void main(String[] args) {
        /* HSQL */
        String className = "org.hsqldb.jdbc.JDBCDriver";
        String url = "jdbc:hsqldb:mem:testdb";
        String user = "sa";
        String passwd = "";
		
		/* JDBC */
		Connection con = null;
		Statement stmt = null;
		PreparedStatement pstmt = null;
		ResultSet rs = null;
		
		/* SQL */
		String sql = null;

		try {
			//1. JDBC Driver Loading
			Class.forName(className);
			
            //2. DB Connection 얻어오기
			con = DriverManager.getConnection(url, user, passwd);
			System.out.println("Connection ok!!!");
			
            //3. Statement 객체 생성 : DB가 수행할 SQL문을 전송하는 역할
			stmt = con.createStatement();
			
            //4. create table
            sql = "CREATE CACHED TABLE employee (id INTEGER IDENTITY, name VARCHAR(100), phone VARCHAR(100))";
            stmt.executeUpdate(sql);

            //5. insert
            sql = "insert into employee values (?, ?, ?)";
            pstmt = con.prepareStatement(sql);
            pstmt.setInt(1, 100);
            pstmt.setString(2, "NHN");
            pstmt.setString(3, "분당");
            int count = pstmt.executeUpdate();
            System.out.println("insert count=" + count);

            //5. select
            sql = "select * from employee where id = " + 100;
			rs = stmt.executeQuery(sql);

			while (rs.next()) {
				System.out.println("id : " + rs.getString(1));
                System.out.println("name : " + rs.getString("name"));
                System.out.println("phone : " + rs.getString(3));
				System.out.println("--------------------------");
			}
			
            sql = "select * from employee where id = ?";
			pstmt = con.prepareStatement(sql);
            pstmt.setInt(1, 100);
			rs = pstmt.executeQuery();
			while (rs.next()) {
				System.out.println("id : " + rs.getString(1));
                System.out.println("name : " + rs.getString("name"));
                System.out.println("phone : " + rs.getString(3));
				System.out.println("--------------------------");
			}
		} catch (ClassNotFoundException ex) {
			System.out.println("Driver loading is failed");
		} catch (SQLException ex) {
			ex.printStackTrace();
		} finally {
            //모든 자원을 반납한다.
			if (stmt != null) {
				try {
					stmt.close();
				} catch (SQLException ex) {
				}
			}
			if (pstmt != null) {
				try {
					pstmt.close();
				} catch (SQLException ex) {
				}
			}
			if (con != null) {
				try {
					con.close();
				} catch (SQLException ex) {
				}
			}
		}
	}
}
```

`HSQL Database Library 의존성 추가`
```xml
<dependencies>
...
        <!-- HyperSQL DB -->
        <dependency>
            <groupId>org.hsqldb</groupId>
            <artifactId>hsqldb</artifactId>
            <version>2.3.2</version>
        </dependency>
...
</dependencies>
```

---

### MyBatis 

Mybatis Persistence Layer Framework

#### Mapper & VO

`NewsMapper`
```java
@Repository
public interface NewsMapper {

    public List<NewsVo> selectArticleList(NewsVo vo);
}
```

`NewsVo`
```java
public class NewsVo {

    private int idx;
    private String title;
    private String content;
    private String writer;
    private String state;
    private String regdate;
}
```

`main/resources/META-INF/mybatis/mapper/kyun/framework/news/newsMapper.xml`
```xml
<mapper namespace="kyun.framework.news.mapper.NewsMapper">

	<select id="selectArticleList" resultType="kyun.framework.news.vo.NewsVo">
		<![CDATA[
			SELECT * FROM SAMPLE  
		]]> 
	</select>

</mapper>	
```

#### DataSource 

##### Connection Pool & DataSource

데이터베이스 연결 시 성능을 향상 시키기 위해서 **커넥션풀**을 사용한다.  
자바에서 커넥션풀을 사용하기 위한 표준 인터페이스가 `DataSource` 이다.

Apach DBCP BasicDataSource 커넥션풀을 사용하기 위해서 다음과 같이 설정을 추가한다.

`datasource-context.xml`
```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="
		http://www.springframework.org/schema/beans 
		http://www.springframework.org/schema/beans/spring-beans.xsd">
        
    <bean id="dataSource" class="org.apache.commons.dbcp.BasicDataSource">
        <property name="driverClassName" value="${db.driver}"/>
        <property name="url" value="${db.url}"/>
        <property name="username" value="${db.username}"/>
        <property name="password" value="${db.password}"/>
        <property name="poolPreparedStatements" value="true" />
        <property name="maxActive" value="100" />
        <property name="maxWait" value="1000" />
    </bean> 

</beans>
```

데이터베이스 연결을 위한 정보는 다음과 같이 프로퍼티로 관리한다.
`datasource.properties`
```xml
db.driver=com.mysql.jdbc.Driver
db.url=Jdbc:mysql://110.15.7.181:3306/YONHAP?useUnicode=true&characterEncoding=UTF8
db.username=yonhap
db.password=cloud3336
```


#### MyBatis 설정 

##### SqlSessionFactory 와 MapperScanner 설정

SqlSessionFactory에서 사용할 DataSource 를 지정한다.
`SQL Mapper XML` 경로와 `Mapper Interface` 스캔을 위한 경로를 지정한다. 

`mybatis-context.xml`
```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="
		http://www.springframework.org/schema/beans 
		http://www.springframework.org/schema/beans/spring-beans-3.0.xsd
		">
        
    <bean id="sqlSessionFactory" class="org.mybatis.spring.SqlSessionFactoryBean">
        <property name="dataSource" ref="dataSource"/>
        <property name="configLocation" value="classpath:/META-INF/mybatis/mybatis-config.xml"/>
        <property name="mapperLocations" value="classpath:/META-INF/mybatis/mapper/**/*.xml" />
    </bean> 
       
    <bean class="org.mybatis.spring.mapper.MapperScannerConfigurer">
        <property name="basePackage" value="kyun.framework.news" />
        <property name="annotationClass" value="org.springframework.stereotype.Repository"/>
    </bean>

</beans>
```

##### MyBatis Framework Configuration 설정 

`mybatis-config.xml`
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE configuration PUBLIC "-//mybatis.org//DTD Config 3.0//EN" "HTTP://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>

	<settings>
		<setting name="cacheEnabled" value="false"/>
		<setting name="callSettersOnNulls" value="true"/>	
		<setting name="useGeneratedKeys" value="true"/>
		<setting name="lazyLoadingEnabled" value="true"/>
		<setting name="defaultStatementTimeout" value="3000"/>
		<setting name="jdbcTypeForNull" value="VARCHAR" />
	</settings>
	
</configuration>
```

##### Spring Application Context 설정

`app-context.xml`
```xml
    <bean class="org.springframework.beans.factory.config.PropertyPlaceholderConfigurer">
        <property name="locations">
            <value>classpath:META-INF/properties/datasource.properties</value>
        </property>
    </bean>

    <import resource="classpath:META-INF/datasource/datasource-context.xml" />
    <import resource="classpath:META-INF/mybatis/mybatis-context.xml" />
```

#### MyBatis Framework 사용을 위한 의존성 추가 

`pom.xml`
```xml
        <!-- Spring -->
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-context-support</artifactId>
            <version>4.2.2.RELEASE</version>
        </dependency>
        
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-jdbc</artifactId>
            <version>4.2.2.RELEASE</version>
        </dependency>
        
        <!-- Spring Test -->
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-test</artifactId>
            <version>4.2.2.RELEASE</version>
            <scope>test</scope>
        </dependency>
        
        <!-- MySQL Driver -->
        <dependency>
            <groupId>mysql</groupId>
            <artifactId>mysql-connector-java</artifactId>
            <version>5.1.37</version>
        </dependency>
        
        <!-- MyBatis -->
        <dependency>
            <groupId>org.mybatis</groupId>
            <artifactId>mybatis</artifactId>
            <version>3.3.0</version>
        </dependency>
        
        <dependency>
            <groupId>org.mybatis</groupId>
            <artifactId>mybatis-spring</artifactId>
            <version>1.2.3</version>
        </dependency>
        
        <!-- DBCP DataSource -->
        <dependency>
            <groupId>commons-dbcp</groupId>
            <artifactId>commons-dbcp</artifactId>
            <version>1.4</version>
        </dependency>
```

#### 테스트 클래스 개발

테스트를 위해서 다음과 같이 테스트 클래스를 작성한다.

`NewsMapperTest.java`
```java
@ContextConfiguration(locations = "classpath:META-INF/spring/app-context.xml")
@RunWith(SpringJUnit4ClassRunner.class)
public class NewsMapperTest {
    
    @Autowired
    NewsMapper mapper;
    
    @Test
    public void selectArticleList() {
        NewsVo vo = new NewsVo();
        List<NewsVo> list = mapper.selectArticleList(vo);
        assertNotNull(list);
    }
}
``` 

---

### JPA

`Team.java`
```java
@Entity
@Table(name = "teams")
public class Team {

    @Id
    @GeneratedValue
    private Integer id;

    private String teamName;

    private Integer rating;

    public String getTeamName() {
        return teamName;
    }

    public void setTeamName(String teamName) {
        this.teamName = teamName;
    }

    public Integer getId() {
        return id;
    }

    public void setId(Integer id) {
        this.id = id;
    }

    public Integer getRating() {
        return rating;
    }

    public void setRating(Integer rating) {
        this.rating = rating;
    }
}
```

`TeamDao.java`
```java
public interface TeamDao {

    public void addTeam(Team team);

    public void updateTeam(Team team);

    public Team getTeam(int id);

    public void deleteTeam(int id);

    public List<Team> getTeams();
}
```

`TeamDaoImpl.java`
```java
@Repository
public class TeamDaoImpl implements TeamDao {

    @Autowired
    private SessionFactory sessionFactory;

    private Session getCurrentSession() {
        return sessionFactory.getCurrentSession();
    }

    public void addTeam(Team team) {
        getCurrentSession().save(team);
    }

    public void updateTeam(Team team) {
        Team teamToUpdate = getTeam(team.getId());
        teamToUpdate.setTeamName(team.getTeamName());
        teamToUpdate.setRating(team.getRating());
        getCurrentSession().update(teamToUpdate);

    }

    public Team getTeam(int id) {
        Team team = (Team) getCurrentSession().get(Team.class, id);
        return team;
    }

    public void deleteTeam(int id) {
        Team team = getTeam(id);
        if (team != null)
            getCurrentSession().delete(team);
    }

    @SuppressWarnings("unchecked")
    public List<Team> getTeams() {
        return getCurrentSession().createQuery("from Team").list();
    }
}
```

`META-INF/properties/application.properties`
```
db.driver=org.hsqldb.jdbc.JDBCDriver
db.url=jdbc:hsqldb:mem:spring
db.username=sa
db.password=

hibernate.dialect=org.hibernate.dialect.HSQLDialect
hibernate.hbm2ddl.auto=create-drop
entitymanager.packages.to.scan=kyun.framework.team.entity
```

`DbConfig.java`
```java
@Configuration
@EnableTransactionManagement
@ComponentScan(basePackages = { "kyun.framework.team" })
@PropertySource("classpath:META-INF/properties/application.properties")
public class DbConfig {

    @Resource
    private Environment env;

    @Bean
    public DataSource dataSource() {
        DriverManagerDataSource dataSource = new DriverManagerDataSource();

        dataSource.setDriverClassName(env.getRequiredProperty("db.driver"));
        dataSource.setUrl(env.getRequiredProperty("db.url"));
        dataSource.setUsername(env.getRequiredProperty("db.username"));
        dataSource.setPassword(env.getRequiredProperty("db.password"));

        return dataSource;
    }

    @Bean
    public LocalSessionFactoryBean sessionFactory() {
        LocalSessionFactoryBean sessionFactoryBean = new LocalSessionFactoryBean();
        sessionFactoryBean.setDataSource(dataSource());
        sessionFactoryBean.setPackagesToScan(env.getRequiredProperty("entitymanager.packages.to.scan"));
        sessionFactoryBean.setHibernateProperties(hibProperties());

        return sessionFactoryBean;
    }

    @Bean
    public HibernateTransactionManager transactionManager() {
        HibernateTransactionManager transactionManager = new HibernateTransactionManager();
        transactionManager.setSessionFactory(sessionFactory().getObject());

        return transactionManager;
    }

    private Properties hibProperties() {
        return new Properties() {
            {
                setProperty("hibernate.dialect", env.getRequiredProperty("hibernate.dialect"));
                setProperty("hibernate.hbm2ddl.auto", env.getRequiredProperty("hibernate.hbm2ddl.auto"));
            }
        };
    }
}
```

`TeamDaoTest.java`
```java
@RunWith(SpringJUnit4ClassRunner.class)
@ContextConfiguration(classes = DbConfig.class)
public class TeamDaoTest {

    @Resource
    TeamDao teamDao;

    @Test
    @Transactional
    public void getTeams() {
        teamDao.getTeams();
    }
}
```