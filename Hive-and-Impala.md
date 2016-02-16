# Exam goals

1. Read and/or create a table in the Hive metastore in a given schema
2. Extract an Avro schema from a set of datafiles using avro-tools
3. Create a table in the Hive metastore using the Avro file format and an external schema file
4. Improve query performance by creating partitioned tables in the Hive metastore
5. Evolve an Avro schema by changing JSON files

# Documentation
http://hive.apache.org/

# 1. Read and/or create a table in the Hive metastore
##### Read
```sql
SELECT id, name FROM users WHERE name = 'Wash' LIMIT 10;
```
##### Create table
```sql
CREATE TABLE users (
 id    INT,
 name  STRING,
 ship  STRING
)
```