# The Client
In a Server->Client infrastructure, the Client connects to a Server that is already listening for Clients on a certain address and port. The Client connects with a specified address and port on the protocol assigned in the Constructor.

## Design
The [Client class](https://github.com/EpicTaco/WrathNet/blob/master/src/wrath/net/Client.java) is a surface class that contains a _Manager_ class that is dependent on the Protocol being used. The Class in charge of protocol and data management would be the [ClientManager class](https://github.com/EpicTaco/WrathNet/blob/master/src/wrath/net/managers/ClientManager.java), with direct subclasses [ClientTcpManager](https://github.com/EpicTaco/WrathNet/blob/master/src/wrath/net/managers/ClientTcpManager.java), [ClientUdpManager](https://github.com/EpicTaco/WrathNet/blob/master/src/wrath/net/managers/ClientUdpManager.java), and [ClientRudpManager](https://github.com/nixfanboy/WrathNet/blob/master/src/wrath/net/managers/ClientRudpManager.java).
### Multi-threading
The WrathNet Engine uses two background threads for each client, one listening for new data coming in (recvThread)(in order to retrieve and organize data s quickly as possible, without missing any data) and another for executing the code specified in the ClientListener according to the onReceive() method overridden by the developer (execThread). This thread is also responsible for detecting compressed data and decompressing it.

## The Client Listener