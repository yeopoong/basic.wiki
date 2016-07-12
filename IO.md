### Java I/O 개요
  1. Stream
  2. 블럭킹/넌블럭킹 
  3. 직렬화

#### I/O Stream 
  * 바이트 스트림
    * InputStream
    * OutputStream
  * 문자 스트림
    * Reader
    * Writer

> Java I/O API 는 `Decorator Pattern` 으로 구현되어 있다.

### NIO
#### 기존 I/O 문제점
  * CPU
  * GC
  * Thread Blocking 