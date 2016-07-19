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


### TCP 넌블로킹 채널 

NIO의 셀렉터(Selecto)를 이용해서 TCP 서버/클라이언트 애플리케이션을 넌블로킹 방식으로 구현한다.

Selector는 멀티 채널의 작업을 싱글 스레드에서 처리할 수 있도록 해주는 멀티플렉서(multiplexor) 역할을 한다. 
채널은 Selector에 자신을 등록할 때 작업 유형을 키(SelectionKey)로 생성하고, 
Selector의 관심키셋(interest-set)에 저장시킨다. 
클라이언트가 처리 요청을 하면 Selector는 관심키셋에 등록된 키 중에서 작업 처리 준비가 된 키를 선택된 키셋(selected-set)에 별도로 저장한다.
그리고 작업 스레드가 선택된 키셋에 있는 키를 하나씩 꺼내어 키와 연관된 채널 작업을 처리하게 된다. 
작업 스레드가 선택된 키셋에 있는 모든 키를 처리하게 되면 선택된 키셋은 비워지고, 
Selector는 다시 관심키셋에서 작업 처리 준비가 된 키들을 선택해서 선택된 키셋을 채운다.

![](image/nio_tcp_non-blocking.png)

SelectionKey의 상수 | 설명 
------------------ | ----
OP_ACCEPT | ServerSocketChannel의 연결 수락 작업 
OP_CONNECT | SocketChannel의 서버 연결 작업 
OP_READ | SocketChannel의 데이터 읽기 작업 
OP_WRITE | SocketChannel의 데이터 쓰기 작업 

넌블로킹에서 작업 스레드를 꼭 하나만 사용할 필요는 없다. 
채널 작업 처리 시 스레드풀을 사용할 수 있다. 
작업 스레드가 블로킹되지 않기 때문에 적은 수의 스레드로 많은 양의 작업을 고속으로 처리할 수 있어 블로킹 방식보다는 서버의 성능이 향상될 수 있다.

#### 서버소켓 채널

`Server.java`
```java
public class Server {

    public static void main(String[] args) {
        Selector selector = null;
        ServerSocketChannel serverSocketChannel = null;

        try {
            selector = Selector.open();
            serverSocketChannel = ServerSocketChannel.open();
            serverSocketChannel.configureBlocking(false);
            serverSocketChannel.bind(new InetSocketAddress(9999));
            serverSocketChannel.register(selector, SelectionKey.OP_ACCEPT);
        } catch (ClosedChannelException e) {
            e.printStackTrace();
        } catch (IOException e) {
            e.printStackTrace();
        }

        while (true) {
            try {
                System.out.println("[연결 기다림]");
                int keyCount = selector.select();

                if (keyCount == 0) {
                    continue;
                }

                Set<SelectionKey> selectedKeys = selector.selectedKeys();
                Iterator<SelectionKey> iterator = selectedKeys.iterator();

                ByteBuffer byteBuffer = null;
                Charset charset = Charset.forName("UTF-8");

                while (iterator.hasNext()) {
                    SelectionKey selectionKey = iterator.next();

                    if (selectionKey.isAcceptable()) {
                        serverSocketChannel = (ServerSocketChannel) selectionKey.channel();
                        SocketChannel socketChannel = serverSocketChannel.accept();

                        socketChannel.configureBlocking(false);
                        SelectionKey key = socketChannel.register(selector, SelectionKey.OP_READ);
                        key.attach(socketChannel);

                        InetSocketAddress isa = (InetSocketAddress) socketChannel.getRemoteAddress();
                        System.out.println("[연결 수락함] " + isa.getHostName());

                    } else if (selectionKey.isReadable()) {
                        SocketChannel socketChannel = null;
                        try {
                            socketChannel = (SocketChannel) selectionKey.attachment();

                            byteBuffer = ByteBuffer.allocate(100);
                            int byteCount = socketChannel.read(byteBuffer);
                            byteBuffer.flip();

                            String data = charset.decode(byteBuffer).toString();
                            System.out.println("[데이터 받기 성공]: " + data);

                            selectionKey.interestOps(SelectionKey.OP_WRITE);
                            selector.wakeup();
                        } catch (Exception e) {
                            e.printStackTrace();
                            socketChannel.close();
                        }

                    } else if (selectionKey.isWritable()) {
                        SocketChannel socketChannel = null;
                        try {
                            socketChannel = (SocketChannel) selectionKey.attachment();

                            byteBuffer = charset.encode("Hello Client");
                            socketChannel.write(byteBuffer);
                            System.out.println("[데이터 보내기 성공]");

                            selectionKey.interestOps(SelectionKey.OP_READ);
                            selector.wakeup();
                        } catch (Exception e) {
                            e.printStackTrace();
                            socketChannel.close();
                        }
                    }

                    iterator.remove();
                }
            } catch (Exception e) {
                e.printStackTrace();
                break;
            }
        }

        if (serverSocketChannel != null && serverSocketChannel.isOpen()) {
            try {
                serverSocketChannel.close();
            } catch (IOException e) {
                e.printStackTrace();
            }
        }

        if (selector != null && selector.isOpen()) {
            try {
                selector.close();
            } catch (IOException e) {
                e.printStackTrace();
            }
        }
    }
}
```

#### 소켓 채널

클라이언트는 블록킹 채널과 동일하다.
