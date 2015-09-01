Once Spark Context is created we can load data stored in Riak buckets into Spark as RDDs.

Lets do a simple but very powerful full bucket read. Yes - we are going to read the content of entire Riak bucket in one command, and it will happen in an efficient partitioned parallel way and get values as Strings:

```scala
 val data = sc.riakBucket[String](new Namespace("bucket-full-of-data"))
      .queryAll()
```

What if you don't want the content of entire bucket, but instead want something specific. Very specific. When you know your keys by name, you can pass them in directly:

```scala
val rdd = sc.riakBucket(new Namespace("FOO"))
      .queryBucketKeys("mister X", "miss Y", "dog Z")
```


What if you want a range of values (say, from 1 to 5000) defined by a numeric 2i index in Riak? Your bucket is "BAR" and your index is "myIndex". 
No problem:

```scala
val rdd = sc.riakBucket(new Namespace("BAR"))
      .query2iRange("myIndex", 1L, 5000L)
```
