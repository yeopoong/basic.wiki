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

[Gradle.org](gradel.org)

> 앤트의 유연함과 메이븐 규약의 특성을 모두 지원하는 그루비 기반의 빌드 플랫폼

#### 설치 및 환경설정 

##### Download
Gradle 사용하기 위해서 다음 파일을 다운로드 받고 압축을 푼다.

>$ https://services.gradle.org/distributions/gradle-2.14-bin.zip  
>$ unzip gradle-2.14-bin.zip 

##### Env
환경변수를 설정한다.

```
GRADLE_HOME=C:\dev\gradle-2.14
PATH=%GRADLE_HOME%\bin
```

설치 및 환경 설정이 완료되면 다음 명령으로 그래들의 버전을 확인한다.
>$ gradle --version 

#### Gradle Intro

  * Plugin & Goal
  Gradel은 메이븐 약

    `build.gradle`
    ```gradle
    apply plugin: 'java'
    ```
    >$ gradle build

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
