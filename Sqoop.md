# Exam goals
1. Import data from a MySQL database into HDFS using Sqoop
2. Export data to a MySQL database from HDFS using Sqoop
3. Change the delimiter and file format of data during import using Sqooop

# Documentation
http://archive-primary.cloudera.com/cdh5/cdh/5/sqoop-1.4.5-cdh5.3.2/SqoopUserGuide.html


# General
## Syntax:

    $ sqoop tool-name [tool-arguments]

## Help:

    $ sqoop help
    $ sqoop help (tool-name)

## MySQL connection:

    $ sqoop list-tables \
        --connect jdbc:mysql://dbhost:3306/dbname \
        --username dbuser \
        --password passwd

#### MySQL server

Login:

    $ mysql -u dbuser -p

List databases:

    $ show databases;

List tables:

    $ use dbname;
    $ show tables;

# 1. Import data from a MySQL database

## Import all tables:

    $ sqoop import-all-tables \
        --connect jdbc:mysql://dbhost/dbname \
        --username dbuser --password passwd

Stored by default as comma-­delimited files

## Import a specific table:

    $ sqoop import \
        --table tablename \
        --target-dir /foo/bar \
        --connect jdbc:mysql://dbhost/dbname \
        --username dbuser --password passwd

target-dir specifies a different base directory. Default is user home.

##  Useful parameters:

### Incremental lastmodified:
Import only new and modified record based on a timestamp in a specified column.

    --incremental lastmodified \
    --check-column last_modification_column_name \
    --last-value '2015-10-21 16:29:00'


### Incremental append:
Import only new records based on the value of the last record in a specified column 

    --incremental append \
    --check-column id \
    --last-value 8648

### Import only specified columns from table:

    --columns "id,number,prefix"

### Where clause:

    --where "prefix='+41'"

# 2. Export data to a MySQL database

    $ sqoop export \
        --table tablename\
        --export-dir /hdfs/data/location \
        --connect jdbc:mysql://dbhost/dbname\
        --username dbuser --password passwd

## Useful parameters:

### Update mode
MySQL will try to insert new row and if the insertion fails with duplicate unique key error it will update appropriate row instead.

    --update-mode allowinsert


# 3. Change the delimiter and file format of data during import

## Delimiter

    --fields-terminated-by "\t"

## File format

#### Imports data to Avro data files:

    --as-avrodatafile

#### Imports data to Parquet files:

    --as-parquetfile

#### Imports data to SequenceFiles:

    --as-sequencefile

#### Imports data as plain text (default):

    --as-textfile


