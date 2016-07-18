### Java I/O 개요

#### I/O Stream 

  * 바이트 스트림
    * InputStream
    * OutputStream

`FileByteStream.java`  
```java
public class FileByteStream {

    public static void main(String[] args) throws IOException {
        copyByte();
        copyBuff();
    }

    private static void copyByte() throws FileNotFoundException, IOException {
        InputStream in = new FileInputStream("in.dat");
        OutputStream out = new FileOutputStream("out.dat");

        int count = 0;
        for (int b; (b = in.read()) != -1; ++count) {
            out.write(b);
        }

        System.err.println(count + " 바이트 복사됨.");
        in.close();
        out.close();
    }

    private static void copyBuff() throws FileNotFoundException, IOException {
        InputStream in = new FileInputStream("in.dat");
        OutputStream out = new FileOutputStream("out.dat");

        int count = 0;
        byte buf[] = new byte[1024];
        for (int cnt; (cnt = in.read(buf)) != -1; count += cnt) {
            out.write(buf, 0, cnt);
        }

        System.err.println(count + " 바이트 복사됨.");
        in.close();
        out.close();
    }
}
```

  * 문자 스트림
    * Reader
    * Writer

`FileCharStream.java`  
```java
public class FileCharStream {

    public static void main(String[] args) throws IOException {
        copyChar();
    }

    private static void copyChar() throws IOException {
        Reader in = new FileReader("in.dat");
        Writer out = new FileWriter("out.dat");

        int count = 0;
        for (int ch; (ch = in.read()) != -1; count++) {
            out.write(ch);
        }

        System.out.println(count + " 문자 복사됨.");
        in.close();
        out.close();
    }
}
```

  * 필터 스트림

    * Buffered
    * PrintWriter

  > Java I/O API 는 `Decorator Pattern` 으로 구현되어 있다.

`FilterStream.java`  
```java
public class FilterStream {

    public static void main(String[] args) throws IOException {
        Reader in = new FileReader("in.dat");
        BufferedReader br = new BufferedReader(in);

        Writer out = new FileWriter("out.dat");
        BufferedWriter bw = new BufferedWriter(out);
        PrintWriter pw = new PrintWriter(bw);

        int count = 0;
        for (String line; (line = br.readLine()) != null; count++) {
            bw.write(line);
            bw.newLine();
//            pw.println(line);
        }

        System.out.println(count + " 행 복사됨.");

        br.close();
        in.close();
        pw.close();
        bw.close();
        out.close();
    }
}
```

### NIO

#### 기존 I/O 문제점

기존의 Java IO가 디스크에서 파일을 읽을 때의 과정은 다음과 같다.
![](image/io.jpg)

  * CPU
    > JVM 내부 버퍼로 복사할 때, CPU가 관여해버기리 때문에, 버퍼에 복사하는 것 자체가 리소스를 잡아먹게 된다. 

  * GC
    > 내부 버퍼로 사용한 메모리가 GC 대상이 된다.

  * Thread Blocking 
    > 기존 자바 IO는 Blocking IO 이다.

#### 파일 채널(File Channel)

java.nio.channels.FileChannel을 이용하여 파일 읽기와 쓰기를 구현한다.

`FileChannelExample.java`  
```java
public class FileChannelExample {

    public static void main(String[] args) throws Exception {
        Path from = Paths.get("in.dat");
        Path to = Paths.get("out.dat");

        FileChannel fileChannelFrom = FileChannel.open(from, StandardOpenOption.READ);
        FileChannel fileChannelTo = FileChannel.open(to, StandardOpenOption.WRITE);

        ByteBuffer buffer = ByteBuffer.allocateDirect(100);

        int byteCount;
        while (true) {
            buffer.clear();
            byteCount = fileChannelFrom.read(buffer);

            if (byteCount == -1)
                break;

            buffer.flip();
            fileChannelTo.write(buffer);
        }

        fileChannelFrom.close();
        fileChannelTo.close();

        System.out.println("파일 복사 성공!!");
    }
}
```

다음 예제는 Files 클래스의 copy() 메소드를 이용해서 파일을 복사한다.

`FileCopy.java`  
```java
public class FileCopy {

    public static void main(String[] args) throws IOException {
        Path from = Paths.get("in.dat");
        Path to = Paths.get("out.dat");

        Files.copy(from, to, StandardCopyOption.REPLACE_EXISTING);
        System.out.println("파일 복사 성공!");
    }
}
```


#### 파일 비동기 채널

* FileChannel의 read()와 write() 메소드는 파일 입출력 작업동안 블로킹(blocking) 된다.  
* 자바 NIO는 불특정 다수의 파일 및 대용량 파일의 입출력 작업을 위해서 비동기 파일 채널(AsynchronousFileChannel)을 별도로 제공하고 있다.

* AsynchronousFileChannel의 특징은 파일의 데이터 입출력을 위해 read()와 write() 메소드를 호출하면 스레드 풀에게 작업 처리를 요청하고 이 메소드들을 즉시 리턴한다.  
* 실질적인 입출력 작업 처리는 스레드 풀의 작업 스레드가 담당한다.  
* 작업 스레드가 파일 입출력을 완료하게 되면 콜백(callback) 메소드가 자동 호출되기 때문에 작업 완료 후 실행해야 할 코드가 있다면 콜백 메소드에 작성하면 된다.

![](image/nio.png)

다음은 예제는 AsynchronousFileChannel을 이용해서 비동기적으로 file0.txt ~ file9.txt 까지 총 10개의 파일을 생성한 후 "Hello World!" 라는 내용을  쓴다.  
그리고 비동기 작업이 완료되었을 때 사용된 바이트 수와 처리를 담당했던 스레드 이름을 콘솔에 출력한다.

`AsynchronousFileChannelExample.java`  
```java
public class AsynchronousFileChannelExample {

    public static void main(String[] args) throws Exception {
        ExecutorService executorService = Executors.newFixedThreadPool(Runtime.getRuntime().availableProcessors());

        for (int i = 0; i < 10; i++) {
            Path path = Paths.get("file" + i + ".txt");

            AsynchronousFileChannel fileChannel = AsynchronousFileChannel
                .open(path, EnumSet.of(StandardOpenOption.CREATE, StandardOpenOption.WRITE), executorService);

            Charset charset = Charset.defaultCharset();
            ByteBuffer buffer = charset.encode("Hello World!");

            class Attachment {
                Path path;
                AsynchronousFileChannel fileChannel;
            }

            Attachment attachment = new Attachment();
            attachment.path = path;
            attachment.fileChannel = fileChannel;

            CompletionHandler<Integer, Attachment> completionHandler = new CompletionHandler<Integer, Attachment>() {

                @Override
                public void completed(Integer result, Attachment attachment) {
                    System.out.println(attachment.path.getFileName() + " : " + result + " bytes written : "
                            + Thread.currentThread().getName());
                    try {
                        attachment.fileChannel.close();
                    } catch (IOException e) {
                    }
                }

                @Override
                public void failed(Throwable exc, Attachment attachment) {
                    exc.printStackTrace();
                    try {
                        attachment.fileChannel.close();
                    } catch (IOException e) {
                    }
                }
            };

            fileChannel.write(buffer, 0, attachment, completionHandler);
        }

        executorService.shutdown();
    }
}
```

> 참고서적: '이것이 자바다'
