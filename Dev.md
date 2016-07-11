### 개발환경
 * JDK 설치   
 http://www.oracle.com/technetwork/java/javase/downloads/index.html
   > $ java -version
 * Eclipse 설치  
 http://www.eclipse.org/downloads/

---

### 자바 시작하기 
 * Maven Project
   > $ pom.xml

 * Hello World Example  
   `HelloWorld.java`
   ```java
    public class HelloWorld {

        public static void main(String[] args) {
            String message = "Hello World!";
            System.out.println(message);
        }
    }
   ```
   > $ javac HelloWorld.java 

 * JVM 구조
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

#### 실습
`Car.java`
```java
public class Car {

    int x;
    int y;
    Color color;

    public void setColor(Color color) {
        this.color = color;
    }

    public void setLocation(int x, int y) {
        this.x = x;
        this.y = y;
    }

    public void move(boolean horizontal) {
        if (horizontal) {
            x = x + 1;
        } else {
            y = y + 1;
        }
    }
}
```

`Road.java`
 ```java
public class Road {

    private Car[] cars = new Car[10];
    private int index;

    public void addCar(Car car) {
        cars[index++] = car;
    }

    public void allCar() {
        for (Car car : cars) {
            System.out.println(car);
        }
    }
}
```

`AutoDriveSystem.java`
```java
public static void main(String[] args) {
        Road road = new Road();

        Car car = new Car();
        car.setColor(Color.RED);
        car.setLocation(20, 100);
        road.addCar(car);
        car.move(true);

        car = new Car();
        car.setColor(Color.YELLOW);
        car.setLocation(50, 200);
        road.addCar(car);
        car.move(true);

        car = new Car();
        car.setColor(Color.BLUE);
        car.setLocation(300, 20);
        road.addCar(car);
        car.move(false);

        road.allCar();
    }
```

---

### 기본문법

#### 기본자료형

* 정수형: byte, char, short, int, long
* 소수형: float, double
* 기타: boolean

> 형변환(Casting): 작은범위에서 큰범위로는 묵시적으로 가능하다.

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

참조: [단위테스트](Test#junit%EC%9D%84-%EC%9D%B4%EC%9A%A9%ED%95%9C-%EB%8B%A8%EC%9C%84%ED%85%8C%EC%8A%A4%ED%8A%B8)

---

### Java Collections Framework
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