The server process and the client process use the system calls in UDP socket programming only. The server address and port number are known to the client. On the other hand, the server does not know the client address in advance. The client address is obtained by the server when it receives a request from a client.

**On the client**: It provides an interface that repeatedly asks the user to enter a request and sends the request to the server. Each reply or error message returned from the server would be printed on the screen, and the client also include an option for user to terminate the process

**On the server**: It repeatedly receives requests from the client, and performs the service and replies to the client who sends the corresponding request. All received request and the replies sent to the client would be printed on the screen

**On the communication channel**: Since the UDP channel is unstable, the message loss and transmission delays in the channel are also considered.