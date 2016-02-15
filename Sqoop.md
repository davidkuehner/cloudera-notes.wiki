##### Goals:
- Import data from a MySQL database into HDFS using Sqoop
- Export data to a MySQL database from HDFS using Sqoop
- Change the delimiter and file format of data during import using Sqooop

##### Resources:
http://archive-primary.cloudera.com/cdh5/cdh/5/sqoop-1.4.5-cdh5.3.2/SqoopUserGuide.html


##### General:
Syntax:

    $ sqoop tool-name [tool-arguments]

Help:

    $ sqoop help
    $ sqoop help (tool-name)

MySQL connection:

    $ sqoop list-tables \
        --connect jdbc:mysql://dbhost/foo \
        --username dbuser \
        --password passwd

##### Import data from a MySQL database into HDFS

Import all tables:

    $ sqoop import-all-tables \
        --connect jdbc:mysql://dbhost/foo \
        --username dbuser --password passwd

Import specific tables:

    $ sqoop import-all-tables \
        --connect jdbc:mysql://dbhost/foo \
        --username dbuser --password passwd


##### Export data to a MySQL database from HDFS
##### Change the delimiter and file format of data during import
###### Delimiter

    --fields-terminated-by "\t"

###### File format

Imports data to Avro data files:

    --as-avrodatafile

Imports data to Parquet files:

    --as-parquetfile

Imports data to SequenceFiles:

    --as-sequencefile

Imports data as plain text (default):

    --as-textfile


