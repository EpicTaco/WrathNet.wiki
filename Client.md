# The Client
In a Server->Client infrastructure, the Client connects to a Server that is already listening for Clients on a certain address and port. The Client connects with a specified address and port on the protocol assigned in the Constructor.

## Compression
Compression in the WrathNet Engine uses the features of the Compression class in the [WrathUtils library](http://github.com/epictaco/wrathutils) to compress and decompress data in either the GZIP or DEFLATE format. GZIP is recommended as the WrathNet engine can also detect if received data is compressed and automatically decompress it, if the CheckForGZIPCompression configuration option is set to true. Having this option enabled will slightly increase latency and resource usage, but will increase compatibility and versatility of the Client. It is not recommended to use compression at all unless data exceeds 512 bytes per packet. If data does exceed 512 bytes per packet, ensure that both the Client and Server receive buffers are set to at least 512 (bytes). Check the [Configuration Page](https://github.com/EpicTaco/WrathNet/wiki/Config) for further information.

**In order to enable compression in a connection,** simply add wrath.net.SessionFlag.GZIP_COMPRESSION to the list of SessionFlags in the constructor of the Client object (third argument, list of flags can be in either Array or Collection format). Both the Server and the Client must have this SessionFlag in order for compressed data to be sent (or, at least, one end has GZIP_COMPRESSION flag and other had CheckForGZIPCompression configuration option set to true for one-way compression) and received.

The declaration of the Client object should look something like this:

    Client c = new Client(wrath.net.Protocol.TCP, new MyCustomClientListener(), new SessionFlag[]{wrath.net.SessionFlag.GZIP_COMPRESSION});

## Design
The [Client class](https://github.com/EpicTaco/WrathNet/blob/master/src/wrath/net/Client.java) is a surface class that contains a _Manager_ class that is dependent on the Protocol being used. The Class in charge of protocol and data management would be the [ClientManager class](https://github.com/EpicTaco/WrathNet/blob/master/src/wrath/net/managers/ClientManager.java), with direct subclasses [ClientTcpManager](https://github.com/EpicTaco/WrathNet/blob/master/src/wrath/net/managers/ClientTcpManager.java) and [ClientUdpManager](https://github.com/EpicTaco/WrathNet/blob/master/src/wrath/net/managers/ClientUdpManager.java).
### Multi-threading
The WrathNet Engine uses two background threads for each client, one listening for new data coming in (recvThread)(in order to retrieve and organize data s quickly as possible, without missing any data) and another for executing the code specified in the ClientListener according to the onReceive() method overridden by the developer (execThread). This thread is also responsible for detecting compressed data and decompressing it.