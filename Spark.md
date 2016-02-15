# Exam goals

1. Load data from HDFS and store results back to HDFS using Spark
2. Join disparate datasets together using Spark
3. Calculate aggregate statistics (e.g., average or sum) using Spark
4. Filter data into a smaller dataset using Spark
5. Write a query that produces ranked or sorted data using Spark

# Documentation
http://spark.apache.org/docs/1.2.1/

# General
Spark can be used either from Spark Shells (spark-shell for scala or pyspark for python) or executed as Spark Applications (Scala, Java, Python).

### Spark-shell
The Spark context is given by the Spark Shell

    Spark context available as sc.
Python:
```python
>>> sc.appName
```
Scala:
```scala
scala> sc.appName
```

# 1. Load data from HDFS and store results back to HDFS
