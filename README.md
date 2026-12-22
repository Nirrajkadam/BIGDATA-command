# Big data study notes

These notes cover Linux, Hadoop, Spark and Kafka. Each guide combines commands with examples and troubleshooting notes. Start with the [study roadmap](00_Roadmap_and_Guide/roadmap.md) or jump to a topic below.

## Reading paths

- **Batch processing** — Follow data from HDFS through MapReduce or Spark SQL, then review how Hive partitions tables.
- **Streaming** — Start with Kafka partitions and replicas, then explore Spark watermarks and windows.
- **Cluster operations** — Review Linux resource limits, YARN scheduling and Hadoop configuration.

## Guides

| Stage | Module | Key Focus Areas | Link to Guide |
|:---|:---|:---|:---|
| **0** | **Roadmap & Study Guide** | Study workflow, certifications, and project roadmap | [Study roadmap](00_Roadmap_and_Guide/roadmap.md) |
| **1** | **Linux & Bash Mastery** | Shell programming, processes, networking, resource limit tuning | [Linux & Bash Guide](01_Linux_and_Bash/linux_bash_mastery.md) |
| **2** | **HDFS Storage Mastery** | Storage internals, block allocation, high availability (HA), federation | [HDFS Storage Guide](02_HDFS_Storage/hdfs_mastery.md) |
| **3** | **MapReduce Compute** | Execution lifecycle, joins (map-side vs reduce-side), cache | [MapReduce Guide](03_MapReduce/mapreduce_mastery.md) |
| **4** | **YARN Resource Management** | Capacity & Fair schedulers, resource calculation, container limits | [YARN Guide](04_YARN_Resource_Manager/yarn_mastery.md) |
| **5** | **Apache Hive Data Warehouse** | Partitions, Buckets, ACID tables, ORC/Parquet optimization, CBO | [Apache Hive Guide](05_Apache_Hive/hive_mastery.md) |
| **6** | **Apache Spark (Core & SQL)** | Catalyst, Tungsten, RDD/DataFrames, memory allocation, Join strategies | [Spark Core & SQL](06_Apache_Spark/spark_core_and_sql.md) |
| **6** | **Apache Spark (Streaming)** | Structured Streaming, Watermarks, sliding windows, stateful operations | [Spark Streaming](06_Apache_Spark/spark_streaming.md) |
| **7** | **Apache Kafka Streaming** | Broker internals, partition sizing, replicas, idempotent producers | [Apache Kafka Guide](07_Apache_Kafka/kafka_mastery.md) |
| **8** | **NoSQL & Internals** | LSM-trees, HBase, Cassandra, Paxos/Raft consensus, CAP Theorem | [NoSQL & Internals](08_NoSQL_and_Distributed_Internals/nosql_and_internals.md) |
| **9** | **Cluster Setup & Deployment** | `core-site.xml`, `hdfs-site.xml`, XML properties, Docker deployments | [Cluster Deployment](09_Cluster_Setup_and_Deployment/cluster_deployment.md) |

The [archive](archive/) contains earlier command sheets and reference notes.
