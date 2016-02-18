# Data Ingest
The skills to transfer data between external systems and your cluster. This includes the following:
### [Sqoop](Sqoop)
- Import data from a MySQL database into HDFS using Sqoop
- Export data to a MySQL database from HDFS using Sqoop
- Change the delimiter and file format of data during import using Sqoop

### [Flume](Flume)
- Ingest real-time and near-real time (NRT) streaming data into HDFS using Flume

### [HDFS commands](HDFS commands)
- Load data into and out of HDFS using the Hadoop File System (FS) commands

# Transform, Stage, Store
### [Spark](Spark)
- Load data from HDFS and store results back to HDFS using Spark
- Join disparate datasets together using Spark
- Calculate aggregate statistics (e.g., average or sum) using Spark
- Filter data into a smaller dataset using Spark
- Write a query that produces ranked or sorted data using Spark

# Data analysis
### [Hive & Impala](Hive, Impala and Avro)
- Read and/or create a table in the Hive metastore in a given schema
- Extract an Avro schema from a set of datafiles using avro-tools
- Create a table in the Hive metastore using the Avro file format and an external schema file
- Improve query performance by creating partitioned tables in the Hive metastore
- Evolve an Avro schema by changing JSON files

Source : https://www.cloudera.com/training/certification/cca-spark.html