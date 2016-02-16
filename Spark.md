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

### Spark Application Python
Template:
```python
from pyspark import SparkContext
if __name__ == "__main__":
  sc = SparkContext()
  <...>
  sc.stop()
```
Running:

    spark-submit example.py args

### Spark Application Scala
Template:
```scala
import org.apache.spark.SparkContext
import org.apache.spark.SparkContext._
object ClassName {
  def main(args: Array[String]) {
    val sc = new SparkContext()
    <...>
    sc.stop()
  }
}
```
Running:

    spark-submit --class ClassName JarFile.jar args

### Spark Application running environment

Local:

    --master local[n]

Cluster:

    --master yarn-cluster

### Pair-RDDs

    (key, value)
    (key, value)
    (key, value)

#### Create Pair-RDDs

    

# 1. Load data from HDFS and store results back to HDFS

Python:
```python
file = sc.textFile("/path/on/hdfs/source.txt")
file.saveAsTextFile("/path/on/hdfs/destination/")

files = sc.wholeTextFiles("/path/on/hdfs/folder/")
```
Scala:
```scala
var file = sc.textFile("/path/on/hdfs/source.txt")
file.saveAsTextFile("/path/on/hdfs/destination/")

var files = sc.wholeTextFiles("/path/on/hdfs/folder/")
```

# 2. Join disparate datasets together
Datasets must be Pair-RDDs

Python:
```python
source1 = sc.textFile("/path/on/hdfs/source1.txt")
source2 = sc.textFile("/path/on/hdfs/source2.txt")
sources = source1.join(source2)
```
Scala:
```scala
var source1 = sc.textFile("/path/on/hdfs/source1.txt")
var source2 = sc.textFile("/path/on/hdfs/source2.txt")
var sources = source1.join(source2)
```

# 3. Calculate aggregate statistics
Dataset must be Double-RDDs

    (numeric)
    (numeric)
    (numeric)
	
Python and Scala:
```scala	
rdd.mean()
rdd.sum()
rdd.variance()
rdd.stdev()
```

# 4. Filter data into a smaller dataset using Spark

Python and Scala:
```python
rdd.filter(f)
rdd.distinct()
rdd.first()
rdd.top(n)
```

# 5. Write a query that produces ranked or sorted data using Spark
Python and Scala:
```python
rdd.sortBy(f,asc: Boolean)
rdd.sortByKey(asc: Boolean)
```