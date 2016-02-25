#Working with Spark Dataframes and Riak TS
To enable DF functionality first steps are 
```scala
val sc = new SparkContext()
val sqlContext = new org.apache.spark.sql.SQLContext(sc)
import sqlContext.implicits._
```
##Read from Riak TS
To read data from existing TS bucket tableName standard SQLContext means can be used providing special “org.apache.spark.sql.riak” data format and using range query expression: 
```scala
val schema = StructType(List(
    StructField(name = "col1", dataType = StringType),
    StructField(name = "col2", dataType = StringType),
    StructField(name = "time", dataType = TimestampType),
    ...
)
...
val df = sqlContext.read   
      .format("org.apache.spark.sql.riak")
      .schema(schema)
      .load(tableName)
      .filter(s"time >= CAST($from AS TIMESTAMP) AND time <= CAST($to AS TIMESTAMP)")
```
Spark riak connector also allows automatic conversion of Timestamps to long (milliseconds) by using setting LongType for Timestamp field in schema.
```scala
val schema = StructType(List(
    StructField(name = "col1", dataType = StringType),
    StructField(name = "col2", dataType = StringType),
    StructField(name = "time", dataType = LongType),
    ...
)
...
val df = sqlContext.read   
      .format("org.apache.spark.sql.riak")
      .schema(schema)
      .load(tableName)
      .filter(s"time >= $from AND time <= $to")
```
Providing schema is optional. If it's not provided it will be inferred using schema discovery to return bucket structure from RiakTS.
```scala
val df = sqlContext.read   
      .format("org.apache.spark.sql.riak")
      .load(tableName)
      .select(“time”, “col1”, “col2”)
      .filter(s"time >= CAST($from AS TIMESTAMP) AND time <= CAST($to AS TIMESTAMP) AND  col1= $value1 AND col2 =$value2")
```
By default timestamps are treated as TimestampType but Spark Riak connector can be told to treat all Timesatamps as Longs (milliseconds) when inferring schema by setting "spark.riakts.bindings.timestamp" option to "useLong". In this case no casting to TIMESTAMP will be required.
```scala
val df = sqlContext.read
      .option("spark.riakts.bindings.timestamp", "useLong")    
      .format("org.apache.spark.sql.riak")
      .load(tableName)
      .filter(s"time >= $from AND time <= $to")
```
Any of the Spark Connector options can be provided in .option() or .options().
```scala
val df = sqlContext.read   
      .option("spark.riak.connection.hosts","myhost:10017")
      .format("org.apache.spark.sql.riak")
      .load(tableName)
      .filter(s"time >= CAST($from AS TIMESTAMP) AND time <= CAST($to AS TIMESTAMP)")
```
Alternatively, org.apache.spark.sql.riak.RiakSQLContext can be created and then queried with range query using sql() method
```scala
val riakSqlContext = new RiakSQLContext(sc, tableName)
val alternativeDf = riakSqlContext.sql(s"SELECT time, col1, col2 from $tableName WHERE time >= CAST($from AS TIMESTAMP) AND time <= CAST($to AS TIMESTAMP) AND  col1= $value1 AND col2 =$value2")
```
## Save DF to Riak TS
Existing inputDF that has the same schema as TS bucket (column order and types) can be saved to Riak TS as follows: 
```scala
inputDF.write
   .option("spark.riak.connection.hosts","myhost:10017")
   .format("org.apache.spark.sql.riak")
   .mode(SaveMode.Append)
   .save(tableName)
```
So far SaveMode.Append is the only mode available.
Any of the Spark Connector options can be provided in .option() or .options().