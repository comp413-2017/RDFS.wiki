Before anything else, make sure that Hive is properly configured/initialized. Note that the following two steps only need to be done once.

- `rm -rf metastore_db/`
- `hive/bin/schematool -initSchema -dbType derby`

Now take the following steps to start up Hive and store its data in erasure coded format under the hood.

- Start a ZooKeeper process `sudo zookeeper/bin/zkServer.sh start`
- Start a NameNode process `rdfs/build/rice-namenode/namenode &`
- Fire up nine datanodes `rdfs/datanode.sh &`
- Run `hdfs ec -setPolicy -path / -policy RS-6-3-1024k` to use EC on the entire RDFS filesystem.
- `hive` and enjoy!