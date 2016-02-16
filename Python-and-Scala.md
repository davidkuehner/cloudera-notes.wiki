# Syntax and tips

##### Lambda

Python:
```
rdd.map(lambda line: line.upper())
```

Scala:
```
rdd.map(line => line.upper())
rdd.map(_.upper())
```

##### Named functions

Python:
```
def myFunction(s):
  t = s
  return t

rdd.map(myFunction)
```

Scala:
```
def myFunction(s: String): String = {
  var t = s
  return t
}
rdd.map(myFunction)
```

##### String

Python:
```
s = "Hello"

"He" in s
len(s)
s.split("l")
s.lower()
s.upper()
```

Scala:
```
var s = "Hello"

s.contains("He")
s.length()
s.split("l")
s.startsWith("H")
s.endsWith("o")
s.toUpperCase()
s.toLowerCase()
s.trim()
```

##### Tuple
Python:
```
pairRdd = sc.wholeTextFiles("/path/on/hdfs/")
pairRddUp = pairRdd.map(lambda pair: (pair[0].upper(),pair[1].upper()))
# or equivalent
pairRddUp = pairRdd.map(lambda (path, content): (path.upper(),content.upper()))
for p in pairRddUp.collect():
   print p[0]
   print p[1]
```

Scala:
```
var pairRdd = sc.wholeTextFiles("/path/on/hdfs/")
var pairRddUp = pairRdd.map(pair => (pair._1.toUpperCase(), pair._2.toUpperCase()))
/* or equivalent */
var pairRddUp = pairRdd.map{case (path,content) => (path.toUpperCase(), content.toUpperCase())}
pairRddUp.foreach(println)
```

##### Array
Python:
```
array = ["apples", "oranges", "pears"]
print array[0]
"apples" in array
for elem in array:
  print elem
```

Scala:
```
val array: List[String] = List("apples", "oranges", "pears")
print array(0)
array contains "oranges"
array.foreach(println)
```