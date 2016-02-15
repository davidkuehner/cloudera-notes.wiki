##### Goals:
- Import data from a MySQL database into HDFS using Sqoop
- Export data to a MySQL database from HDFS using Sqoop
- Change the delimiter and file format of data during import using Sqooop

##### Resources:
http://archive-primary.cloudera.com/cdh5/cdh/5/sqoop-1.4.5-cdh5.3.2/SqoopUserGuide.html


##### General:
    sqoop COMMAND [ARGS]


    sqoop list-tables \
        --connect jdbc:mysql://dbhost/foo \
        --username dbuser \
        --password passwd

##### Import data from a MySQL database into HDFS


##### Export data to a MySQL database from HDFS
##### Change the delimiter and file format of data during import
###### Delimiter
`--fields-terminated-by "\t"`
###### File format
``
