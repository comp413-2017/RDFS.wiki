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
  - DataNode’s RPCServer is also used as a [“transfer server.”](https://github.com/comp413-2017/RDFS/blob/develop/rice-datanode/source/main.cc#L52) for communication [between Data Nodes](https://github.com/comp413-2017/RDFS/blob/dce1acf39f925e7460a91c91e502985b636039e2/rice-datanode/source/data_transfer_server.cc#L286) and from clients to Data Nodes.
    - [Transfer Server handles connections, write requests, read requests, and makes packets.](https://github.com/comp413-2017/RDFS/blob/dce1acf39f925e7460a91c91e502985b636039e2/rice-datanode/include/data_transfer_server.h)

## Datanode <--> Namenode communication
- Occurs through zookeeper ((wiki page)[https://github.com/comp413-2017/RDFS/wiki/Zookeeper-Overview]).
- There is a Zookeeper Client running on each type of node, for communication with the zookeeper system.
  - [DataNode client](https://github.com/comp413-2017/RDFS/blob/develop/zookeeper/source/zk_dn_client.cc)
    - Talks to ZooKeeper to: notify NameNode of its health, process work items on queues.
  - [NameNode client](https://github.com/comp413-2017/RDFS/blob/develop/zookeeper/source/zk_nn_client.cc)
    - Talks to ZooKeeper to: watch DataNode health, put items on DataNode work queues, [perform client-requested operations](https://github.com/comp413-2017/RDFS/blob/develop/zookeeper/source/zk_nn_client.cc#L213)

## Protobuf
- Google’s protobuffer is the serialization method that HDFS uses for RPC calls.
- [RDFS replicates these RPC calls](https://github.com/comp413-2017/RDFS/blob/develop/proto/ClientNamenodeProtocol.proto#L41). The format of supported proto messages defines the RPC interface for a client to connect to a Datanode or Namenode.
- Protos are defined [here](https://github.com/comp413-2017/RDFS/tree/develop/proto).

