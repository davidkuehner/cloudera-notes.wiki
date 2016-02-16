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
  # Do things here
  t = s
  return t

rdd.map(myFunction)
```

Scala:
```
def myFunction(s: String): String = {
  var t = s
  t
}
rdd.map(myFunction)
```