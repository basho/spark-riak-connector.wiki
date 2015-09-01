Quick practical how-to guide for new users of Spark Riak Connector

All of the examples are currently based on the 1.0.0 release of the connector. 
If your spark project uses maven, include the following dependency to enable Spark Riak Connector:

```xml
<dependencies>
    <dependency>
        <groupId>com.basho</groupId>
        <artifactId>spark-riak-connector</artifactId>
        <version>1.0.0</version>
    </dependency>
    ...
</dependencies>
```

If your Spark application is going to be written in Java, add the following dependency in addition to the one above:

```xml
<dependency>
    <groupId>com.basho</groupId>
    <artifactId>spark-riak-connector-java</artifactId>
    <version>1.0.0</version>
</dependency>
```
## Examples
* [[Creating Spark Context|Creating-Spark-Context]]
* [[Loading data from Riak into Spark|Loading-from-Riak]]
* [[Saving data into Riak from Spark|Saving-into-Riak]]
