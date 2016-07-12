### Thread
A `thread` is a smallest unit of executable code  
working with multiple thread is called `Multithreading`.

#### Thread State
State | Desc
----- | ----
NEW   | 쓰레드 객체는 생성되었지만, 아직 시작되지는 않은 상태
RUNNABLE | 쓰레드가 실행중인 상태
BLOCKED | 쓰레드가 실행 중지 상태이며, 모니터 락이 풀리기를 기다리는 상태
WAITING |쓰레드가 대기중인 상태
TIMED_WAITING | 특정 시간만큼 쓰레드가 대기중인 상태
TERMINATED | 쓰레드가 종료된 상태

#### Thread Life Cycle 
![](image/thread_state.png)

---

##### Thread

```java
public class ThreadSample extends Thread {

	@Override
	public void run() {
		System.out.println("This is ThreadSample's run() method.");
	}
}
```

> ThreadSample thread = new ThreadSample();  
	thread.start();

##### Runnable

```java
public class RunnableSample implements Runnable {

	@Override
	public void run() {
		System.out.println("This is RunnableSample's run() method.");
	}
}
```
> RunnableSample runnable = new RunnableSample();    
	new Thread(runnable).start();

---

#### Race condition 

> Race Condition 이란 두 개 이상의 프로세스가 공통 자원을 병행적으로(concurrently) 읽거나 쓸 때, 
공용 데이터에 대한 접근이 어떤 순서에 따라 이루어졌는지에 따라 그 실행 결과가 달라지는 상황을 말한다.  

>Race condition이 발생하게 되면 모든 쓰레드에 원하는 결과가 발생하는 것을 보장할 수 없으므로 이러한 상황은 반드시 피해야 한다. 
이를 피하는 방법은 크게 mutual exclusion과 critical section으로 나누어 볼 수 있다.

##### Critical section 

>쓰레드의 입장에서 보면 쓰레드의 어떤 부분은 자신만의 데이터를 가지고 열심히 계산만 하는 부분이 있고 공용데이터에 값을 저장하거나 읽어오는 부분이 있다. 
공용 데이터에 접근하는 부분을 특별히 critical region 또는 critial section이라고 부른다. 
따라서 프로세스란 측면에서 보았을 때 어떤 두 프로세스가 동시에 critical section에 들어가지 않도록 할 수 있다면 race condition을 피할 수 있다.

##### Automic Operation

```
amount += amount;
```

##### Mutual Exclusionn 

>Race condition을 해결하기 위해서는 두개 이상의 쓰레드가 공용 데이터에 동시에 접근하는 것을 막아야 한다. 
즉 한 쓰레드가 공용 데이터를 사용하고 있으면 다른 쓰레드가 그 자원을 사용하지 못하도록 막거나, 
다른 쓰레드가 이미 공용 자원을 사용하고 있으면 이 프로세스가 그 자원을 사용하지 못하도록 막으면 race condition을 피할 수 있다. 
각각이 서로 공용자원의 사용을 막는다는 의미에서 이런 접근을 상호 배제(mutual exclusion)이라고 부른다. 

##### 동기화(Synchronize)

```java
public synchronized void add(Object obj)
```

```java
public void remove(…) {
    // code here
    synchronized(this) {
        // critical code here
    }
    // code here
}
```

실습> 아래의 코드에서 문제가 되는 부분을 수정하세요.

```java
public class Sync implements Runnable {

    @Override
    public void run() {
        System.out.println(">>>" + Thread.currentThread().getName() + ": started");
        if (Thread.currentThread().getName().equals("one")) {
            stepA();
        } else {
            stepB();
        }
    }

    private synchronized void stepA() {
        System.out.println("started A");
        System.out.println("Do something");
        System.out.println("end A");
    }

    private synchronized void stepB() {
        System.out.println("started B");
        System.out.println("Do something");
        System.out.println("end B");
    }

    public static void main(String[] args) {
        Sync sync = new Sync();

        Thread t1 = new Thread(sync, "one");
        Thread t2 = new Thread(sync, "two");

        t1.start();
        t2.start();
    }
}
```

#### Concurrency

쓰레드는 다음과 같은 성능상의 문제점이 발생할 수 있다.

> * 소규모의 많은 요청이 들어올 경우 쓰레드 생성 및 종료에 따른 오버헤드가 발생한다.  
> * 생성되는 쓰레드 개수에 제한이 없기 때문에 OutOfMemoryError가 발생할 수 있다.  
> * 많은 수의 쓰레드가 실행될 경우, 쓰레드 스케줄링에 따른 오버헤드가 발생한다.

이런 문제점 때문에 동시에 다수의 요청을 처리해야 하는 어플리케이션에서는 쓰레드 풀을 사용하여 동시에 실행될 수 있는 쓰레드의 개수를 제한하는 것이 일반적이다.

자바5부터 새롭게 추가된 Concurrency API는 작업을 실행하기 위한 Executor 인터페이스를 제공하고 있으며, 
쓰레드 풀, 큐 등 다양한 Executor 구현체를 제공하고 있다. 
따라서, 앞서 Thread를 직접 사용할 때의 문제점을 해소할 수 있게 되었다.