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
);
```
# 2. Extract an Avro schema from a set of datafiles using avro-tools
```cmd
$ avro-tools
Available tools:
    <...>
    getschema  Prints out schema of an Avro data file.
    <...>
```

Idea, if datafiles is avrodata:

    $ avro-tools getschema datafile.avro > datafile.avsc


# 3. Create a table in the Hive metastore using the Avro file format and an external schema file
Impala inline spec:
```sql
CREATE TABLE users (
  id    INT,
  value STRING
)
STORED AS AVRO
TBLPROPERTIES (
    'avro.schema.literal'='{
        "name": "my_user_record",
        "type": "record",
        "fields": [
            {"name":"id", "type":"int"},
            {"name":"value", "type":["null","string"]}
        ]
    }'
);
```
Impala external spec:
```sql
CREATE TABLE users (
  id    INT,
  value STRING
)
STORED AS AVRO
TBLPROPERTIES (
    'avro.schema.url'='hdfs://localhost:8020/avro_schemas/users.avsc'
);
```
Hive inline spec:
```sql
CREATE TABLE users
  ROW FORMAT SERDE 'org.apache.hadoop.hive.serde2.avro.AvroSerDe'
  STORED AS INPUTFORMAT 'org.apache.hadoop.hive.ql.io.avro.AvroContainerInputFormat'
  OUTPUTFORMAT 'org.apache.hadoop.hive.ql.io.avro.AvroContainerOutputFormat'
TBLPROPERTIES (
    'avro.schema.literal'='{
        "name": "my_user_record",
        "type": "record",
        "fields": [
            {"name":"id", "type":"int"},
            {"name":"value", "type":["null","string"]}
        ]
    }'
);
```
or
```sql
CREATE TABLE users
  STORED AS AVRO
TBLPROPERTIES (
    'avro.schema.literal'='{
        "name": "my_user_record",
        "type": "record",
        "fields": [
            {"name":"id", "type":"int"},
            {"name":"value", "type":["null","string"]}
        ]
    }'
);
```

Hive external spec:
```sql
CREATE TABLE users
  ROW FORMAT SERDE 'org.apache.hadoop.hive.serde2.avro.AvroSerDe'
  STORED AS INPUTFORMAT 'org.apache.hadoop.hive.ql.io.avro.AvroContainerInputFormat'
  OUTPUTFORMAT 'org.apache.hadoop.hive.ql.io.avro.AvroContainerOutputFormat'
TBLPROPERTIES (
    'avro.schema.url'='hdfs://localhost:8020/avro_schemas/users.json'
);
```
or
```sql
CREATE TABLE users
  STORED AS AVRO
TBLPROPERTIES (
    'avro.schema.url'='hdfs://localhost:8020/avro_schemas/users.json'
);
```

# 4. Improve query performance by creating partitioned tables in the Hive metastore
```sql
CREATE TABLE users (
  id    INT,
  value STRING
)
PARTITIONED BY (dt STRING, country STRING);
```

# 5. Evolve an Avro schema by changing JSON files
```json
{
  "namespace" : "ch.kuehner.avro",
  "name" : "User",
  "type" : "record",
  "fields" : [ 
      { "name" : "username", "type" : "string" }, 
      { "name" : "number", "type" : "int" }, 
      { "name" : "color", "type" : ["null", "string"] } 
  ]
}
```