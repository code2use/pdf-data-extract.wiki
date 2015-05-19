/*
 * Created on Jan 19, 2005
 */

import java.io.*;
import java.net.Socket;
import java.net.ServerSocket;

/**
 *
 */
public class Server2 extends Thread {
	/** socket used to communicate with client */
	private Socket from;
	private InputStream fromInputStream;
	private OutputStream fromOutputStream;

	/** socket used to communicate with server */
	private Socket to;
	private InputStream toInputStream;
	private OutputStream toOutputStream;

	public Server2(Socket from, Socket to, String name) throws Exception {
		super(name);
		this.from = from;
		this.fromInputStream = from.getInputStream();
		this.fromOutputStream = from.getOutputStream();

		this.to = to;
		this.toInputStream = to.getInputStream();
		this.toOutputStream = to.getOutputStream();
	}

	private static FileOutputStream fos = null;
	private static synchronized void print(String s) {
		try {
			if (fos == null) {
				System.out.print(s);
			} else {
				fos.write(s.getBytes());
			}
		} catch (IOException ex) {
			throw new RuntimeException();
		}
	}

	public void run() {
		try {
			byte[] data = new byte[1024];
			int firstByte = -1;
			while (!from.isClosed() && !to.isClosed() && (firstByte = fromInputStream.read())!=-1) {
				int bytesRead = 1;
				data[0] = (byte)firstByte;

				if (fromInputStream.available() > 0) {
					bytesRead += fromInputStream.read(data, 1, data.length - 1);
				}
				toOutputStream.write(data, 0, bytesRead);
				print(this.getName() + ">>>>>>>>>>>>>>>>>>>\r\n");
				print(new String(data, 0, bytesRead) + "\r\n");
			}

			if (!from.isClosed()) {
				System.out.println("Client side socket is not closed. Closing it now!!\r\n");
				from.close();
			}
			if (!to.isClosed()) {
				System.out.println("Server side socket is not closed. Closing it now!!\r\n");
				to.close();
			}

			System.out.println("Connections are closed. Going out now!!\r\n");
		} catch (Throwable t) {
			System.out.println(this.getName());
			t.printStackTrace();
			throw new RuntimeException();
		}
	}

	public static void main(String[] args) throws Exception {
		// terminal client port 3389
		fos = new FileOutputStream("server.log");
		int listenPort = Integer.parseInt(args[0]);
		String serverIpAddress = args[1];
		int serverPort = Integer.parseInt(args[2]);
		// create a server socket
		ServerSocket serverSocket = new ServerSocket(listenPort);

		int count = 0;
		// keep accepting connections from clients
		while (true) {
			Socket clientSideSocket = serverSocket.accept();
			Socket serverSideSocket = new Socket(serverIpAddress, serverPort);
			new Server2(clientSideSocket, serverSideSocket, "Client->Server").start();
			new Server2(serverSideSocket, clientSideSocket, "Server->Client").start();
		}
	}
}