### 개발환경 설정

#### JDK 설치   
http://www.oracle.com/technetwork/java/javase/downloads/index.html

환경변수에 `JAVA_HOME`을 설정한다.  
다음과 같이 `java` 명령을 실행하여 정상 설치 및 설정을 확인하다. 
> $ java -version  

#### Eclipse 설치  
http://www.eclipse.org/downloads/

---

### 자바 프로젝트 시작하기 

#### 프로젝트 생성

Eclipse에서 File> New > Maven Project를 선택한다.  
[X] Create a simple project 에 체크한다.
![](image/maven_new.png)

Group Id : nhn  
Artifact Id: nhn  
Packaging: `war` 를 선택하고 Finish를 클릭한다.
![](image/maven_next.png)

프로젝트가 생성되고 다음과 같이 `pom.xml` 파일이 생성된 것을 확인할 수 있다.
```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>nhn</groupId>
  <artifactId>nhn</artifactId>
  <version>0.0.1-SNAPSHOT</version>
  <packaging>war</packaging>
</project>
```

Java Compiler 버전을 JDK 1.8 버전으로 설정하기 위해서 다음을 추가한다.  
`web.xml is missing` 오류를 방지하기 위해서 maven-war-plugin 설정도 추가한다. 

`pom.xml`
```xml
    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.5</version>
                <configuration>
                    <source>1.8</source>
                    <target>1.8</target>
                    <encoding>UTF-8</encoding>
                </configuration>
            </plugin>
            <plugin>
                <artifactId>maven-war-plugin</artifactId>
                <version>2.4</version>
                <configuration>
                    <warSourceDirectory>src/main/webapps</warSourceDirectory>
                    <failOnMissingWebXml>false</failOnMissingWebXml>
                </configuration>
            </plugin>
        </plugins>
    </build>
```

Eclipse 프로젝트의 JRE System Library 버전을 변경하기 위해서 다음을 수행한다.  
프로젝트에서 마우스 오른쪽 버튼을 클릭하고 팝업 메뉴에서 Maven > Update Project... 를 수행한다.

다음과 같이 JRE System Library 버전이 변경된다.
![](image/eclipse_project.png)

#### Java Application   

`HelloWorld.java`
```java
public class HelloWorld {

    public static void main(String[] args) {
        String message = "Hello World!";
        System.out.println(message);
    }
}
```

Eclipse에서는 디폴트로 자동컴파일이 설정되어 있기 때문에 Run > Run 을 클릭하면 실행 결과를 콘솔 창에서 확인할 수 있다.

참고> 명령행 콘솔해서 실행하는 방법  
소스코드를 컴파일한다.
> $ javac HelloWorld.java 

클래스를 실행한다.
> $ java HelloWorld

---

### JVM 구조

* Static
* Stack
* Heap

---

### 객체지향

#### 객체지향의 특징
>  * Abstraction
>  * Encapsulation
>  * Inheritance
>  * Polymorphism


---

### 기본문법

#### 기본자료형

* 정수형: byte, char, short, int, long
* 소수형: float, double
* 기타: boolean

> 형변환(Casting): 자료형의 범위가 작은것에서 큰것으로는 묵시적 형변환이 가능하다.

#### 제어문

* 조건문: if, switch 
* 반복문: for, while, do-while 

#### 배열

* 선언
```java
int[] arr1 = new int[3];
```
* 초기화
```java
int[] arr2 = {1, 2, 3}; 
```

* 다차원 배열
```java
int[][] arr3 = new int[3][3]; 
```

* Ragged Array
```java
int[][] arr4 = new int[3][]; 
arr4[0] = new int[1];
arr4[1] = new int[2];
arr4[2] = new int[3];
```

* 실습  

다음의 `List` 자료구조를 다음의 인터페이스와 **배열**을 이용하여 구현하세요.

`List.java`
```java
public interface List {
    public void add(Object obj);
    public void update(int index, Object value);
    public void remove(int index);

    public int getSize();
    public Object get(int i);
}
```

다음의 단위테스크 클래스를 사용하여 테스트가 모두 성공하도록 구현한다.  
[단위테스트 클래스](Test#junit%EC%9D%84-%EC%9D%B4%EC%9A%A9%ED%95%9C-%EB%8B%A8%EC%9C%84%ED%85%8C%EC%8A%A4%ED%8A%B8)

---

### Java Collections Framework

자바 콜렉션 프레임워크는 자료구조를 구현해 놓은 자바 라이브러리이다.

주요 인터페이스와 자주 사용하는 클래스는 다음과 같다.
* Collection   
The root interface in the *collection hierarchy*.
* List 
An ordered collection (also known as a *sequence*).
  * ArrayList
* Set  
A collection that contains no duplicate elements.
  * HashSet 
* Map  
An object that maps keys to values.
  * HashMap 

---

### 예외처리

![예외클래스의 구조](image/Exception-Class.png)
#### Throwable
 The `Throwable` class is the superclass of all errors and exceptions in the Java language.

#### Error
오류(Error)는 시스템에 비정상적인 상황이 생겼을 때 발생한다. 
이는 시스템 레벨에서 발생하기 때문에 심각한 수준의 오류이다. 
따라서 개발자가 미리 예측하여 처리할 수 없기 때문에, 
애플리케이션에서 오류에 대한 처리를 신경 쓰지 않아도 된다.

#### Exception
오류가 시스템 레벨에서 발생한다면, 
예외(Exception)는 개발자가 구현한 로직에서 발생한다. 
즉, 예외는 발생할 상황을 미리 예측하여 처리할 수 있다. 
또한, 예외는 개발자가 처리할 수 있기 때문에 예외를 구분하고 그에 따른 처리 방법을 명확히 알고 적용하는 것이 중요하다.

* Catched Exception
  * Exception
* Uncatched Exception
  * RuntimeException

#### 예외처리 구문

* try ~ catch ~ finally 

```java
int[] intArray = new int[5];

try {
    System.out.println(intArray[5]);
} catch (Exception e) {
    System.out.println(intArray.length);
} finally {
    System.out.println("Here is finally");
}
System.out.println("This code should run.");
```

* throw & throws 

```java
public void throwException(int number) throws Exception {
    try {
        if (number > 12) {
            throw new Exception("Number is over than 12");
        }
    } catch (Exception e) {
        throw e;
    }
}
```