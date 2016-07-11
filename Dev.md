### 개발환경
 * JDK 설치   
 http://www.oracle.com/technetwork/java/javase/downloads/index.html
   > $ java -version
 * Eclipse 설치  
 http://www.eclipse.org/downloads/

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

### 객체지향

#### 객체지향의 특징
>  * Abstraction
>  * Encapsulation
>  * Inheritance
>  * Polymorphism

#### 실습
`Car`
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

`Road`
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

`AutoDriver`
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

`AutoDriveSystem`
```java
public class AutoDriveSystem {

    public static void main(String[] args) {
        Road road = new Road();

        Car car = launchCar(20, 100, Color.RED);
        road.add(car);
        car.drive(true, 10);

        car = launchCar(50, 200, Color.YELLOW);
        road.add(car);
        car.drive(true, 20);

        car = launchCar(300, 20, Color.BLUE);
        road.add(car);
        car.drive(false, 30);
    }

    private static Car launchCar(int x, int y, Color color) {
        Car car = new Car();
        car.setBackground(color);
        car.setSize(10, 10);
        car.setLocation(x, y);

        return car;
    }
}
```


#### 기본문법

##### 기본자료형

* 정수형: byte, char, short, int, long
* 소수형: float, double
* 기타: boolean

> 형변환(Casting): 작은범위에서 큰범위로는 묵시적으로 가능하다.

##### 제어문

* 조건문: if, switch 
* 반복문: for, while, do-while 

##### 배열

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

다음의 인터페이스를 배열을 이용하여 구현하세요.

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

참조: [단위테스트](Test#2)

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

### Lambda
 * Maven 
 * Gradle
 * Nexus

### QA
 * Test 
   * JUnit
   * Cobertura
 * SonarQube

### CI(Continuous Integration) 
 * Jenkins 
