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
$ java -jar ~/avro-tools-1.7.4.jar
Available tools:
      compile  Generates Java code for the given schema.
     fromjson  Reads JSON records and writes an Avro data file.
     fromtext  Imports a text file into an avro data file.
      getmeta  Prints out the metadata of an Avro data file.
    getschema  Prints out schema of an Avro data file.
       tojson  Dumps an Avro data file as JSON, one record per line.
       totext  Converts an Avro data file to a text file.
```

Ideas:
```cmd
$ java -jar ~/avro-tools-1.7.4.jar fromjson user.json
$ java -jar ~/avro-tools-1.7.4.jar getschema user.avro
```
```cmd
$ java -jar ~/avro-tools-1.7.4.jar fromtext  user.json
$ java -jar ~/avro-tools-1.7.4.jar getschema user.avro
```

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
    'avro.schema.url'='hdfs://localhost:8020/avro_schemas/users.json'
);
```
Hive inline spec:
```sql
CREATE TABLE users
  ROW FORMAT SERDE 'org.apache.hadoop.hive.serde2.avro.AvroSerDe'
  STORED AS INPUTFORMAT 'org.apache.hadoop.hive.ql.io.avro.AVROContainerInputFormat'
  OUTPUTFORMAT 'org.apache.hadoop.hiev.ql.io.avro.AvroContainerOutputFormat'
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
  STORED AS INPUTFORMAT 'org.apache.hadoop.hive.ql.io.avro.AVROContainerInputFormat'
  OUTPUTFORMAT 'org.apache.hadoop.hiev.ql.io.avro.AvroContainerOutputFormat'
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
  "type": "record", 
  "name": "LongList",
  "aliases": ["LinkedLongs"],                      // old name for this
  "fields" : [
    {"name": "value", "type": "long"},             // each element has a long
    {"name": "next", "type": ["null", "LongList"]} // optional next element
  ]
}
```