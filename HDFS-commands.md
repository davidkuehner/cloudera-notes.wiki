# Exam goals
1. Load data into and out of HDFS using the Hadoop File System (FS) commands

# Documentation
http://archive-primary.cloudera.com/cdh5/cdh/5/hadoop-2.5.0-cdh5.3.2/

# General
hadoop fs is deprecated, I suspect that hdfs dfs will be used in the exam.

# 1. Load data into and out of HDFS

#### get

Usage: hdfs dfs -get [-ignorecrc] [-crc] <src> <localdst>

Copy files to the local file system. Files that fail the CRC check may be copied with the -ignorecrc option. Files and CRCs may be copied using the -crc option.

Example:

    hdfs dfs -get /user/hadoop/file localfile
    hdfs dfs -get hdfs://nn.example.com/user/hadoop/file localfile

#### put

Usage: hdfs dfs -put <localsrc> ... <dst>

Copy single src, or multiple srcs from local file system to the destination file system. Also reads input from stdin and writes to destination file system.

    hdfs dfs -put localfile /user/hadoop/hadoopfile
    hdfs dfs -put localfile1 localfile2 /user/hadoop/hadoopdir

#### mkdir

Usage: hdfs dfs -mkdir [-p] <paths>

Takes path uri's as argument and creates directories.

Options:

The -p option behavior is much like Unix mkdir -p, creating parent directories along the path.

Example:

    hdfs dfs -mkdir /user/hadoop/dir1 /user/hadoop/dir2

#### cp
Usage: hdfs dfs -cp [-f] [-p | -p[topax]] URI [URI ...] <dest> 

Example:

    hdfs dfs -cp /user/hadoop/file1 /user/hadoop/file2

#### ls

Usage: hdfs dfs -ls <args> 

Example:

    hdfs dfs -ls /user/hadoop/file1
