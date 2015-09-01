To be able to save your calculation results from Spark into a Riak bucket you need to first add this import line at the top of your application:

```scala
import com.basho.spark.connector.writer.{WriteDataMapper, WriteDataMapperFactory}
```

Lets assume we want the output persisted into the bucket named "FOO"
Here is how we write data from Spark RDD into the "FOO" bucket:

```scala
rdd.saveToRiak(new Namespace("FOO"))
```
