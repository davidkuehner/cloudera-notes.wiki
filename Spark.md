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
Each element has the form key,value.
If the key is sortable through an implicite conversion it becomes an Ordered-RDD.

    (key, value)
    (key, value)
    (key, value)

##### Create Pair-RDDs

Python:
```python
pairRdd = rdd.map(lambda line: (line.split(" ")[0], line))
# or equivalent
pairRdd = rdd.keyBy(lambda line: line.split(" ")[0])
# prepare word count
pairRdd = rdd.flatMap(lambda line: line.split(" ")).map(lambda word: (word, 1))
```
Scala:
```scala
var pairRdd = rdd.map(line => (line.split(" ")(0), line))
/* or equivalent */
var pairRdd = rdd.keyBy(line => line.split(" ")(0))
/* prepare word count */
var pairRdd = rdd.flatMap(line => line.split(" ")).map(word => (word,1))
```

### Double-RDDs
Each element can be converted to a Double value. This form allows many mathematical operations like mean, sum, histogram, variance, ...

    (numeric)
    (numeric)
    (numeric)

### Collect data from RDD
Those RDD operations are called Actions
Python and Scala:
```python
rdd.collect()
rdd.count()
rdd.countByKey() 
rdd.first()
rdd.take(n)
rdd.saveAsTextFile(path)
rdd.foreach(f)
```

Python:
```python
rdd.map(lambda (key,(pair1,pair2)): (key,pair1))
```
Scala:
```scala
rdd.map{case (key,(pair1,pair2)) => (key,pair1)}
```

### Pattern Matching with map
Python:
```python
rdd.map(lambda (key,(pair1,pair2)): (key,pair1))
```
Scala:
```scala
rdd.map{case (key,(pair1,pair2)) => (key,pair1)}
```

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
substractedSources = source1.substract(source2)
intersectedSources = source1.intersection(source2)
unitedSources = source1.union(source2) /* (V).union(W) = (V)+(W)  /!\ can introduce duplicates */ 
zippedSources = source1.zip(source2) /* (V).zip(W) = (V1,W1),(V2,W2),... */

source1Pair = source1.keyBy(line => line.split(" ")[0])
source2Pair = source2.keyBy(line => line.split(" ")[0])
joinedSources = source1Pair.join(source2Pair) /* (K,V).join(K,W) = (K,(V,W)) */
```
Scala:
```scala
var source1 = sc.textFile("/path/on/hdfs/source1.txt")
var source2 = sc.textFile("/path/on/hdfs/source2.txt")
var substractedSources = source1.substract(source2)
var intersectedSources = source1.intersection(source2)
var unitedSources = source1.union(source2) /* (V).union(W) = (V)+(W)   /!\ can introduce duplicates  */
var zippedSources = source1.zip(source2) /* (V).zip(W) = (V1,W1),(V2,W2),... */

var source1Pair = source1.keyBy(line => line.split(" ")(0))
var source2Pair = source2.keyBy(line => line.split(" ")(0))
var joinedSources = source1Pair.join(source2Pair) /* (K,V).join(K,W) = (K,(V,W)) */
```

# 3. Calculate aggregate statistics
Dataset must be Double-RDDs
	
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