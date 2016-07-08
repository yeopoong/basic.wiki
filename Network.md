### Network
 1. 통신방식: TCP/UDP
   * Socket
   * ServerSocket
 2. 전문
 3. 성능  
   * Socket Pool
   * 비동기
   * Two way

#### 통신방식: Protocol
 * One way: 같은 소켓
   * 동기 
   * 비동기
 * Two way: 다른 소켓 

 > 비동기 통신을 사용할 경우, 요청이 동기거래이면 응답전문에서 요청 쓰레드를 찾을 수 있는 방법을 고려해야 한다. 

#### 전문
  * Header
  * Body
  * 고려사항: 포멧, 파싱(Decode/Encode), 반복, 가변
  * XML, JSON
  * Object, Thrift, ProtoBuff

#### Emulator
  * Client -> Server
    * 전문: H(4) + B(가변)
    * 통신규약: Header를 수신에서 전문길이값을 읽어온 후에 나머지 데이터를 수신한다.
  * 서버는 멀티유저를 커버하기 위해서 쓰레드(WorkerThread)를 사용한다.