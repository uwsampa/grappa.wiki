Apache Hadoop includes a distributed file system called "HDFS" which we plan to use in some incarnation in Grappa.

For now, we have the latest stable version of Hadoop downloaded from [hadoop.apache.org](http://hadoop.apache.org/common/releases.html#Download), installed at:
`/sampa/share/hadoop-1.0.3`

## Environment variables:
```bash
JAVA_HOME=/usr/lib/jvm/java-1.6.0-openjdk-1.6.0.0.x86_64
HADOOP_HOME=/sampa/share/hadoop-1.0.3
LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$JAVA_HOME/jre/lib/amd64/server:$HADOOP_HOME/c++/Linux-amd64-64/lib:$HADOOP_HOME/lib/native/Linux-amd64-64
CLASSPATH=$(echo $HADOOP_HOME/*.jar | tr ' ' ':'):$(echo $HADOOP_HOME/lib/*.jar | tr ' ' ':'):$HADOOP_HOME/conf
```

## Building
Include/library flags:
```bash
-I$(HADOOP_HOME)/c++/Linux-amd64-64/include
-I$(HADOOP_HOME)/src/c++/libhdfs
-I$(JAVA_HOME)/include
-L$(HADOOP_HOME)/c++/Linux-amd64-64/lib
-L$(JAVA_HOME)/jre/lib/amd64/server
-lhdfs
-ljvm
```

## Daemons
Configuration files for HDFS are in `$(HADOOP_HOME)/conf`.

* `masters`: n71.sampa
* `slaves`: [grappa nodes]?
* `core-site.xml`, `mapred-site.xml`, `hdfs-site.xml`: Configure various things like:
	 - where daemons run (n71 & all Grappa nodes)
	 - block size, amount of memory for caching, etc.
	 - amount of duplication (1)
	 - where hadoop files go on each of the 'slaves' (/scratch/hadoop.{name,data})

### Startup/teardown
```bash
> cd $(HADOOP_HOME)
# (note: if things are going wrong, must first physically delete HDFS data on all nodes)
    # start shell on all grappa nodes (assuming that's where HDFS's data lives)
    > clush -bw `sinfo -p grappa -o '%N' -h`
    > rm -rf /scratch/hadoop.data
    > quit
# set up & format HDFS (need to do this the first time)
> bin/hadoop namenode -format
# ssh to master node
> ssh n71.sampa  
# start dfs daemons (should see nameservers & dataservers start up)
# note: this must be called from the master node or else the nameserver will be running in the wrong place
> bin/start-dfs.sh
# shutdown
> bin/stop-dfs.sh
```

### Interact with FS on cmdline
You can't interact with the HDFS stuff directly, so you have to go through the Hadoop executable. Note: it seems to work best to give an "absolute" path for HDFS destinations ("/" refers to the root of HDFS's filesystem).

```bash
# 'ls'
> $(HADOOP_HOME)/bin/hadoop dfs -ls /grappa_ckpts
# Copy files into HDFS, they should get distributed across 
> $(HADOOP_HOME)/bin/hadoop dfs -put <localfile> <dst>
# List the rest of the available filesystem commands
> $(HADOOP_HOME)/bin/hadoop dfs
