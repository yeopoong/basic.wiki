### 개발환경
 * JDK 설치 
   > $ java -version
 * Eclipse 설치
 * Plugin 설치

### 자바 시작하기 
 * Maven Project
   > $ pom.xml
 * HelloWorld
   > $ javac HelloWorld.java 
 * JVM 구조
   * Static
   * Stack
   * Heap

#### 객체지향
`객체지향의 특징`
>  * Abstraction
>  * Encapsulation
>  * Inheritance
>  * Polymorphism

`개요`
>  * Overriding
>  * Overloading

  * Class
  * Interface
  * Abstract
 
##### 실습
`Car`
```java
public class Car {

    int speed;

    public void moveLocation(boolean horizontal) {
    }

    public void drive(boolean horizontal, int interval) {
    }
}
```

`Road`
 ```java
 public class Road {

    public void addCar(Car car) {
    }
}
```

`AutoDriver`
```java
public class AutoDriver {

    private Car car;

    private long interval;
    boolean horizontal;

    public AutoDriver(Car car, boolean horizontal, long interval) {
        this.car = car;
        this.horizontal = horizontal;
        this.interval = interval;
    }

    public void run() {
        Point p = car.getLocation();

        while (p.x < 590 && p.y < 390) {
            car.moveLocation(horizontal);

            try {
                Thread.sleep(interval);
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
            
            p = car.getLocation();
        }

        car.removeCar();
    }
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

##### 연산자

* 정수형: byte, char, short, int, long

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
`Ragged Array`
```java
int[][] arr4 = new int[3][]; 
arr4[0] = new int[1];
arr4[1] = new int[2];
arr4[2] = new int[3];
```

### Collection Framework
 * List 
 * Map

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
