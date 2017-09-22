## Namenode commands from Client
- When the NameNode's [`main.cc`](https://github.com/comp413-2017/RDFS/blob/develop/rice-namenode/source/main.cc) runs, it starts up an [RPCServer](https://github.com/comp413-2017/RDFS/blob/develop/rpcserver/source/rpcserver.cc) that can receive and parse messages from RDFS clients.
- This RPCServer has a [handler registered for each available client command](https://github.com/comp413-2017/RDFS/blob/develop/rice-namenode/source/ClientNamenodeProtocolImpl.cc#L349). So, the RPC messages recognizable by the server define the client-namenode interface.
- Each registered handler has a corresponding method in [`ClientNamenodeProtocolImpl`](https://github.com/comp413-2017/RDFS/blob/develop/rice-namenode/source/ClientNamenodeProtocolImpl.cc). 
  - These methods take the proto-serialized message and parse it's arguments. [Here](https://github.com/comp413-2017/RDFS/blob/develop/rice-namenode/source/ClientNamenodeProtocolImpl.cc#L53) is an example.
  - Messages are received as strings and parsed into specific proto types. The proto type determines the argument format, which ZooKeeper and the Namenode understand because they use the shared [proto definitions](https://github.com/comp413-2017/RDFS/tree/develop/proto).
  - The NameNodeImpl calls a corresponding ZooKeeper method (in the [Zookeeper NameNode client](https://github.com/comp413-2017/RDFS/blob/develop/zookeeper/source/zk_nn_client.cc#L406)). Zookeeper has access to the actual data and metadata. It takes the arguments and command type, performs the command, and returns response to the NameNode.
  - The NameNode feeds the result to RPCServer, which responds to the client with another proto-serialized message.

## Datanode commands from Client
- Same structure as NameNode.
  - [`main.cc`](https://github.com/comp413-2017/RDFS/blob/develop/rice-datanode/source/main.cc#L23) with RPCServer initialization.
  - [Impl](https://github.com/comp413-2017/RDFS/blob/develop/rice-datanode/source/ClientDatanodeProtocolImpl.cc#L144) with handlers.
  - DataNode’s RPCServer is also used as a [“transfer server.”](https://github.com/comp413-2017/RDFS/blob/develop/rice-datanode/source/main.cc#L52) This is used to stream data blocks between Datanode's and from clients to Datanodes.