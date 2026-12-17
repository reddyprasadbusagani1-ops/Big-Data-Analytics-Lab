
# Experiment 01 – Hadoop Installation and HDFS Operations

## Aim

To install and configure Apache Hadoop and perform basic file operations using Hadoop Distributed File System (HDFS).

## Software Requirements

- Windows 11
- WSL2
- Ubuntu 26.04.1 LTS
- OpenJDK 17
- Apache Hadoop 3.5.0

## Hadoop Configuration

- Hadoop Home: `~/hadoop`
- HDFS URI: `hdfs://localhost:9000`
- NameNode Directory: `/home/reddyprasad/hadoop_data/namenode`
- DataNode Directory: `/home/reddyprasad/hadoop_data/datanode`
- Replication Factor: 1

## Procedure

1. Installed Java and Apache Hadoop.
2. Configured Hadoop environment variables.
3. Configured `core-site.xml` and `hdfs-site.xml`.
4. Formatted the NameNode.
5. Started HDFS services.
6. Created an HDFS user directory.
7. Created a local sample text file.
8. Uploaded the file to HDFS.
9. Listed and retrieved the uploaded file.

## Important HDFS Commands

| Command | Purpose |
|---|---|
| `start-dfs.sh` | Start HDFS services |
| `jps` | Check Hadoop Java processes |
| `hdfs namenode -format` | Format NameNode (initial setup only) |
| `hdfs dfs -mkdir -p /user/reddyprasad` | Create HDFS directory |
| `hdfs dfs -put sample.txt /user/reddyprasad/` | Upload file |
| `hdfs dfs -ls /user/reddyprasad` | List files |
| `hdfs dfs -cat /user/reddyprasad/sample.txt` | Read file |
| `stop-dfs.sh` | Stop HDFS services |

## Sample Input

```text
Welcome to Hadoop HDFS
```

## Verified Output

```text
Welcome to Hadoop HDFS
```

## Result

Successfully installed and configured Apache Hadoop 3.5.0 and performed HDFS directory creation, file upload, file listing, and file reading operations.

## Author

**BUSAGANI REDDY PRASAD**

B.Tech – Artificial Intelligence and Data Science

