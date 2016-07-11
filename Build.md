### Maven

#### Maven Intro

  * Plugin & Goal
    >$ mvn [plugin]:[goal]

  * Task
    >$ mvn [task]  

    * compile
    * package
    * install
    * deploy
    * clean

  * Dependency
    * groupId
    * artifactId
    * version
    ```xml
    <dependency>
        <groupId>org.mybatis</groupId>
        <artifactId>mybatis</artifactId>
        <version>3.3.0</version>
    </dependency>
    ```
    
#### Maven Project
Eclipse 에서 Maven 프로젝트 생성

---

### Gradle

#### 설치 및 환경설정 

> [Gradle.org](gradel.org)

##### Download

>$ wget https://services.gradle.org/distributions/gradle-2.14-bin.zip  
>$ unzip gradle-2.14-bin.zip 

##### Env

```
GRADLE_HOME=C:\dev\gradle-2.14
PATH=%GRADLE_HOME%\bin
```

#### 기본명령어 



### tasks
>$ gradle tasks   

   
### build
>$ gradle build   

  * classes
  * reports
  * libs

참조: http://spring.io/guides/gs/gradle/

#### Gradle Intro

  * Plugin & Goal
    >$ gradle buil

    `build.gradle`
    ```gradle
    apply plugin: 'java'
    ```

  * Task
    >$ gradle tasks   

    * compile
    * package
    * install
    * deploy
    * clean

  * Dependency
    * group
    * name
    * version

    ```gradle
    dependencies {
        compile group: 'commons-collections', name: 'commons-collections', version: '3.2'
        testCompile group: 'junit', name: 'junit', version: '4.+'
    }
    ```

#### Gradle Project
Eclipse 에서 Gradle 프로젝트 생성

`build.gradle`
```gradle
apply plugin: 'java'
apply plugin: 'eclipse'

sourceCompatibility = 1.8
version = '1.0'

jar {
    manifest {
        attributes 'Implementation-Title': 'Gradle Quickstart',
                   'Implementation-Version': version
    }
}

repositories {
    mavenCentral()
}

dependencies {
    compile group: 'commons-collections', name: 'commons-collections', version: '3.2'
    testCompile group: 'junit', name: 'junit', version: '4.+'
}

test {
    systemProperties 'property': 'value'
}

uploadArchives {
    repositories {
       flatDir {
           dirs 'repos'
       }
    }
}
```
