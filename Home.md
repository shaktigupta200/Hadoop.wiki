<b> Hadoop Ecosystem </b> <br/>
<img src="https://github.com/shaktigupta200/saltstack/blob/master/hadoopoverview.png" alt="Haddop Ecosystem" height="400px" width="800px"/>

<u>**Hadoop Nodes**</u> <br/>
1. Name node
2. Secondary Name node
3. Data Node
4. Client Node  
<br/><br/>
**Namenode** - A single process on a machine which keeps track of where all HDFS blocks are, and many datanodes that store the data. The NameNode is the centerpiece of an HDFS file system. It keeps the directory tree of all files in the file system, and tracks where across the cluster the file data is kept. It does not store the data of these files itself.<br/>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Client applications talk to the NameNode whenever they wish to locate a file, or when they want to add/copy/move/delete a file. The NameNode responds the successful requests by returning a list of relevant DataNode servers where the data lives.<br/>
     &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; The NameNode is a Single Point of Failure for the HDFS Cluster. HDFS is not currently a High Availability system. When the NameNode goes down, the file system goes offline. <br/><br/>
<b>Secondary Name node -</b>There is an optional SecondaryNameNode that can be hosted on a separate machine. It only creates checkpoints of the namespace by merging the edits file into the fsimage file and does not provide any real redundancy. Hadoop 0.21+ has a BackupNameNode that is part of a plan to have an HA name service, but it needs active contributions from the people who want it (i.e. you) to make it Highly Available.
<br/><br/>
<b> Client Node -</b> Client nodes have Hadoop installed with all the cluster settings, but are neither master or worker nodes. Instead, the client node loads data into the cluster, submits MapReduce jobs describing how that data should be processed, and then retrieves or views the results of the job when processing is finished.


