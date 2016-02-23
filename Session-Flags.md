# The SessionFlag enum
The [SessionFlag enum](https://github.com/EpicTaco/WrathNet/blob/master/src/wrath/net/SessionFlag.java) in the package wrath.net specifies specific available options for a network connection, such as Multicasting (UDP only), Compression, and SSL (TCP only). To add session flag(s) to a connection, simple include a list of desired session flags in the constructor of either the Client or the Server object.

## Compression
Compression in the WrathNet Engine uses the features of the Compression class in the [WrathUtils library](http://github.com/epictaco/wrathutils) to compress and decompress data in the GZIP format. GZIP is recommended as the WrathNet engine can also detect if received data is compressed and automatically decompress it, if the CheckForGZIPCompression configuration option is set to true. Having this option enabled will slightly increase latency and resource usage, but will increase compatibility and versatility of the Client. It is not recommended to use compression at all unless data exceeds 512 bytes per packet. If data does exceed 512 bytes per packet, ensure that both the Client and Server receive buffers are set to at least 512 (bytes). Check the [Configuration Page](https://github.com/EpicTaco/WrathNet/wiki/Config) for further information.

**In order to enable compression in a connection,** simply add wrath.net.SessionFlag.GZIP_COMPRESSION to the list of SessionFlags in the constructor of the Client or Server object (third argument, list of flags can be in either Array or Collection format). Both the Server and the Client must have this SessionFlag in order for compressed data to be sent (or, at least, one end has GZIP_COMPRESSION flag and other had CheckForGZIPCompression configuration option set to true for one-way compression) and received.

The declaration of the Client object should look something like this:

    Client c = new Client(wrath.net.Protocol.TCP, new MyCustomClientListener(), new SessionFlag[]{wrath.net.SessionFlag.GZIP_COMPRESSION});

The declaration of the Server object should look something like this:

    Server s = new Server(wrath.net.Protocol.TCP, new MyCustomServerListener(), new SessionFlag[]{wrath.net.SessionFlag.GZIP_COMPRESSION});

## Multicasting
Multicasting is a way to send and receive data from multiple Clients simultaneously. It is only supported with UDP and rUDP, and is only enabled on the Server. **Multicasting is currently a planned feature and does not work currently.**

## SSL
SSL (Secure Socket Layer) is a TCP-based protocol for both the Server and Client (both Server and Client must have SSL enabled in order to communicate using this protocol). SSL encrypts all data being sent and received, but slows the speed of the networking engine significantly. **SSL is currently a planned feature and does not work currently.**