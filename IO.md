### Java I/O 개요
  1. Stream
  2. 블럭킹/넌블럭킹 
  3. 직렬화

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
  * CPU
  * GC
  * Thread Blocking 
