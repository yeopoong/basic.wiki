### TCP Socket 

#### Socket

`SocketClient.java`
```java
public class SocketClient {

	public static void main(String[] args) {
		SocketClient sample = new SocketClient();

		for (int loop = 0; loop < 3; loop++) {
            sample.sendSocketData("I like Java at " + new Date());
        }

        sample.sendSocketData("EXIT");
	}

	public void sendSocketData(String data) {
		Socket socket = null;
		
		try {
			System.out.println("Client:Connecting");
			socket = new Socket("127.0.0.1", 9999);
			System.out.println("Client:Connect status=" + socket.isConnected());
			
			Thread.sleep(1000);
			
			OutputStream os = socket.getOutputStream();
			BufferedOutputStream out = new BufferedOutputStream(os);

			byte[] bytes = data.getBytes();
			out.write(bytes);
			System.out.println("Client:Sent data");

			out.close();
            System.out.println("Client:closed");
		} catch (IOException e) {
			e.printStackTrace();
		} catch (InterruptedException e) {
			e.printStackTrace();
		} finally {
			if (socket != null) {
				try {
					socket.close();
				} catch (IOException e) {
					e.printStackTrace();
				}
			}
		}
	}
}
```

#### ServerSocket

`SocketServer.java`
```java
public class SocketServer {

	public static void main(String[] args) {
        ServerSocket server = null;
        Socket client = null;

        try {
            server = new ServerSocket(9999);
            while (true) {
                System.out.println("Server:Waiting for request.");
                client = server.accept();
                System.out.println("Server:Accepted.");

                InputStream is = client.getInputStream();
                BufferedReader br = new BufferedReader(new InputStreamReader(is));

                String data = null;
                StringBuilder receivedData = new StringBuilder();
                while ((data = br.readLine()) != null) {
                    receivedData.append(data);
                }
                System.out.println("Received data:" + receivedData);

                br.close();
                is.close();
                client.close();

                if (receivedData.toString().equals("EXIT")) {
                    System.out.println("Stop SocketServer");
                    break;
                }
                System.out.println("-----------------------");
            }

        } catch (IOException e) {
            e.printStackTrace();
        } finally {
            if (server != null) {
                try {
                    server.close();
                } catch (IOException e) {
                    e.printStackTrace();
                }
            }
        }
	}
}
```

### TCP 블로킹 채널 

NIO를 이용해서 TCP 서버/클라이언트 애플리케이션을 블로킹 방식으로 구현한다.

![](image/nio_tcp_blocking.png)

데이터를 받기 위해 read() 메소드를 호출하면 상대방이 데이터를 보내기 전까지는 블로킹(blocking) 되는데, 
read() 메소드가 블로킹 해제되고 리턴되는 경우는 다음 세 가지 이다.

블로킹이 해제되는 경우 | 리턴 값
-------------------- | ------
상대방이 데이터를 보냄 | 읽은 바이트 수 
상대방이 정상적으로 SocketChannel의 close() 호출 | -1 
상대방이 비정상적으로 종료 | IOException 발생 


#### 서버소켓 채널

`Server.java`
```java
public class Server {

    public static void main(String[] args) {
        ServerSocketChannel serverSocketChannel = null;

        try {
            serverSocketChannel = ServerSocketChannel.open();
            serverSocketChannel.configureBlocking(true);
            serverSocketChannel.bind(new InetSocketAddress(9999));

            while (true) {
                System.out.println("[연결 기다림]");
                SocketChannel socketChannel = serverSocketChannel.accept();
                InetSocketAddress isa = (InetSocketAddress) socketChannel.getRemoteAddress();
                System.out.println("[연결 수락함] " + isa.getHostName());

                ByteBuffer byteBuffer = null;
                Charset charset = Charset.forName("UTF-8");

                byteBuffer = ByteBuffer.allocate(100);
                int byteCount = socketChannel.read(byteBuffer);
                byteBuffer.flip();

                String data = charset.decode(byteBuffer).toString();
                System.out.println("[데이터 받기 성공]: " + data);

                byteBuffer = charset.encode("Hello Client");
                socketChannel.write(byteBuffer);
                System.out.println("[데이터 보내기 성공]");
            }
        } catch (Exception e) {
            e.printStackTrace();
        }

        if (serverSocketChannel.isOpen()) {
            try {
                serverSocketChannel.close();
            } catch (IOException e1) {
                e1.printStackTrace();
            }
        }
    }
}
```


#### 소켓 채널

`Client.java`
```java
public class Client {

    public static void main(String[] args) {
        SocketChannel socketChannel = null;

        try {
            socketChannel = SocketChannel.open();
            socketChannel.configureBlocking(true);

            System.out.println("[연결 요청]");
            socketChannel.connect(new InetSocketAddress("localhost", 9999));
            System.out.println("[연결 성공]");

            ByteBuffer byteBuffer = null;
            Charset charset = Charset.forName("UTF-8");

            byteBuffer = charset.encode("Hello Server");
            socketChannel.write(byteBuffer);
            System.out.println("[데이터 보내기 성공]");

            byteBuffer = ByteBuffer.allocate(100);
            int byteCount = socketChannel.read(byteBuffer);
            byteBuffer.flip();

            String data = charset.decode(byteBuffer).toString();
            System.out.println("[데이터 받기 성공]: " + data);

        } catch (Exception e) {
            e.printStackTrace();
        }

        if (socketChannel.isOpen()) {
            try {
                socketChannel.close();
            } catch (IOException e1) {
                e1.printStackTrace();
            }
        }
    }
}
```



