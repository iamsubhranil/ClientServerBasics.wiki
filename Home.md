# ClientServerBasics - The wiki
### Everything need to know and everything new about ClientServerBasics

**What is this is all about?**
It is just a simple project to emulate a simple client-server communication using JavaFX GUI. It wasn't started to be in the state it is currently in, far more complicated than the one it was meant to be. It presently supports communicating to a server via creating a client from the main GUI. Also from the same GUI, a server can be created for allowing communications from a client which is, like all other servers, can be potentially dangerous for the residing PC.

* **Client** 

    ***How to connect to a server?***
Start the application. In "Create a client" panel, enter the address of the server you want to connect to. Enter the port of the same. Click on "Connect". It's that simple. The program will automatically manage the process of connecting to the server. If the connection succeeds, you'll be presented a client window containing your and the server's addresses and ports. If the connection fails, you'll be presented with an error message in the main window.

    ***How to communicate with the server?***
The client window will contain a text area for showing server response, and at the bottom, there will be a text field which will collect your response and send that to server after you hit the Enter key. For now, all responses are terminated as the HTTP standard for denoting the end of a line, i.e. with '/r/n'. That means anything you write in the text field goes to the server as a single line. For now, you can neither receive nor send any byte streams other than a character to the server, i.e. bulk communication is still not possible.

    ***How to close the connection?***
Closing the client window will immediately terminate the connection to the server, and all the streams attached to the server will be flushed and closed. If you were in the middle of a transaction with the server, the server will face an error. However, it cannot always be guaranteed that the *connection* with the server will be terminated. The threads for the streams will be stopped surely. That means even if the server sends any message after a failed closing attempt, it'll be stored in the stream and won't be operated by any means whatsoever. This can cause an overflow condition in some cases, but the case of a failure closing attempt is very rare itself.

    *The client will be upgraded massively in future.*


* **Server**

    ***How to create a server?***
Start the application. In "Create server" panel, enter the port you want to attach the server to. Click on "Create". If the port is unavailable for some reason, i.e. already occupied or the port is out of range.