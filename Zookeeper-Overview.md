## Design Principles #  
- All of the metadata and the communication between NameNodes and DataNodes are stored in ZooKeeper. Therefore, NameNodes and DataNodes never talk to each other directly.
- The NameNode doesn’t need to store any metadata to be functional. 
- Tasks that require timeouts (heartbeats, waiting for BLOCK_RECEIVED acknowledgements) assume that the global clocks are in sync.
- Some tasks require a NameNode to iterate over an entire directory of ZNodes. This is slow, but these operations only occurs on small directories or infrequently.


## NameNode #  
- NameNodes only need to communicate with DataNodes to tell them to delete blocks or replicate blocks. 
  - They send these commands by putting items onto work queues in Zookeeper's filesystem.
  - Each DataNode has its own delete queue and replicate queue in ZooKeeper.
  - NameNodes write items to the queues, and DataNodes watch their respective queues for new commands.
- NameNode operations that require multiple Zookeeper calls are stored in a WorkQueue.
  - If a NameNode dies while performing a multi-step task, another can take it's place using this queue.
  - Implications:
    - The subtasks must not change during their execution.
    - Executing a subtask more than once does not change the correctness of the full task.
      - i.e. There may exist more replicas of a block in the system than the replication factor at a given time. These COULD be cleaned up every once in awhile by daemon NameNode processes (currently not implemented).


## DataNode #  
- DataNodes communicate with the NameNodes by putting items onto a workqueue and by modifying ZNodes in ZooKeeper’s “/health” directory.

## ZNode Tree Structure #  

Each bullet point represents a root level ZNode in ZooKeeper. The nested bullet points represent ZNode children.

\* Represents a mutable data element.

- file_system