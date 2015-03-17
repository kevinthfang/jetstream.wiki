![Overview](../wiki/images/jestream_hdfs_flow.png?raw=true)

Jetstream provides HdfsBatchProcessor to support the capabilities of loading data to Hadoop HDFS.

HdfsBatchProcessor is an implementation of AbstractBatchEventProcessor {{link}}, which supports the full capability of the Jetstream batch processing. For the details of the batch processing please goto this {{link}} page. HdfsBatchProcessor loads the data from different partitions into different files in HDFS. It provides several extension points to let the user control how to oganize the folder structure in HDFS, what's the format of the data in HDFS, how to convert from the Jetstream event to that format, etc.

The HdfsBatchProcessor can be linked to a batch inbound channel. The batch inbound channel is the source of the data that can be loaded to HDFS. A typical batch inbound channel is the InboundKafkaChannel, which consumes data from Kafka. For the details of InboundKafkaChannel, please goto this {{link}} page.

# Capabilities
* **No Data Loss**. HdfsBatchProcesser takes the at-least-once strategy to load the data. It only commits the offset of the upstream channel when it successfully end a file. If any exeption or and rebalance happens. The offset will not be committed. So that the missed events could be resent.
* **Avoid duplication**. HdfsBatchProcessor has 2 features to avoid the duplication. One is that it writes the data to a tmp file and rename the file to the dest file only before the offset commit. Another is that it checks the offset of each event and try to avoid the duplicated offsets.
* **Extensible progress control**. The HdfsBatchProcessor coordinates the data loading from each working host. And it isolates the progress controlling of the data loading (when to start/end a folder, how to mark a folder as completed, how to orginize the stats, etc.) apart from the data loading. So that the user can implemetes their own way to organize the folders and stats.
* **Extensible event transformation and serialization **. The HdfsBatchProcessor provides and extensible way to let the user control how to transform the jetstream event to the destination data format and how to serialize the event to the HDFS files. It provides build-in event writers for text, sequence file and avro format.

# User Guide
## Create a HDFS client bean
To create a HDFS client, you need to first specify a config bean. This is the spring configuration.
```xml
<bean id="yourHdfsClientConfig"
    class="com.ebay.jetstream.event.processor.hdfs.HdfsClientConfig">
    <!-- [Required] Url string of your HDFS name node. -->
    <property name="hdfsUrl" value="hdfs://your.hdfs.host:port" />
    <!-- [Required] The user name that has the access to the HDFS. -->
    <property name="user" value="user1" />
    <!-- [Optional] Properties of hadoop Configuration. -->
    <property name="hadoopProperties">
        <props>
            <prop key="dfs.datanode.socket.write.timeout">60000</prop>
            <prop key="dfs.replication">3</prop>
            <prop key="dfs.support.append">true</prop>
        </props>
    </property>
</bean>
```

You can then create a Hdfs client bean using the config bean
```xml
<bean id="yourHdfsClient" class="com.ebay.jetstream.event.processor.hdfs.HdfsClient">
    <property name="config" ref="yourHdfsClientConfig" />
</bean>
```

A HdfsClient hold the file system client of the HDFS library and encapsulate the api to HDFS. If you have multiple HdfsBatchProcessor instances. Your instances can share the same HdfsClient.

## Configure your HDFS processor
You can specify a config bean for HdfsBatchProcessor, as follows:
```xml
<bean id="yourHdfsBatchProcessorConfig"
    class="com.ebay.jetstream.event.processor.hdfs.HdfsBatchProcessorConfig">
    <!-- [Required] The output folder in HDFS. -->
    <property name="outputFolder" value="/your/output" />
    <!-- [Required] The working folder in HDFS, which stores the tmp files. -->
    <property name="workingFolder" value="/your/working" />
    <!-- [Optional] The working folder in HDFS, which stores the error files. Required only when logErrorEvents is true -->
    <property name="errorFolder" value="/your/error" />
    <!-- [Optional] When HDFS can't be accessed, how long will it wait to retry. Default is 60000. -->
    <property name="waitForFsAvaliableInMs" value="60000" />
    <!-- [Optional] How long will it wait after each HDFS file is finished and closed. Defualt is 2000-->
    <property name="waitForFileCloseInMs" value="2000" />
    <!-- [Optional] Whether error events should be saved. Defualt is true-->
    <property name="logErrorEvents" value="true" />
    <!-- [Optional] The interval of the success check task. The task checks whether a folder should be completed. Defualt is 300000-->
    <property name="successCheckInterval" value="300000" />
    <!-- [Optional] The suffix of the error file. Defualt is '.error'-->
    <property name="errorFileSuffix" value=".error" />
</bean>
```

## Specify a progress controller
A progress controller controls the folder structure in the HDFS. It decides when to move to a new folder, when a folder is completed, what's the names of the folders, what's the additional stats for each files, where to store the stats of each file, etc. The progress controller is an extensible interface that is opened to the users. So that the users can decides their own logics. 

Jetstream provides a build-in progress controller: TimeBasedProgressController. The TimeBasedProgressController organizes the folders by the timestamp of the events. It store the data in the folder structure like yyyyMMdd/HH_mm (User can specify their own format). It checks whether the data loading of one time slot is finished by every working node. If the data loading is finished, it generates the success file for that time slot. It also caches the stats of each file in the progress store. And aggregate the stats to the final success file.

### Configure a TimeBasedProgressController
This is the spring configuration to specify a config bean for TimeBasedProgressController.
```xml
<bean id="yourTimeBasedProgressControllerConfig"
    class="com.ebay.jetstream.event.processor.hdfs.progress.TimeBasedProgressControllerConfig">
    <!-- [Optional] The key of the timestamp property in the jetstream event. If it is not specified, the controller uses the system timestamp when the event is passed to the processor-->
    <property name="timestampKey" value="timestamp" />
    <!-- [Optional] The interval of each folder. Default is 3600000 (1 hour)-->
    <property name="folderIntervalInMs" value="3600000" />
    <!-- [Optional] This controls when to move to the next folder. If the ratio of the event from next time slot excceed this, the controller will tell the processor to move to the next folder. Default is 0.3-->
    <property name="moveToNextRatio" value="0.3" />
    <!-- [Optional] The format of the folder, in the Java date format. Defualt is 'yyyyMMdd/HH_mm' -->
    <property name="folderPathFormat" value="yyyyMMdd/HH_mm" />
    <!-- [Optional] When there is no previous folders. The controller will sample the events to caculate the current time slot. How many events will the controller take 1 sample across. Default is 50 -->
    <property name="eventSampleFactor" value="50" />
    <!-- [Required] The unique name of this controller. Used for identifying the path of this controller in the progress store. -->
    <property name="identifier" value="processor1" />
    <!-- [Required] Data center of this node. Used in the path in the progress store -->
    <property name="dataCenter" value="dc1" />
    <!-- [Optinal] How many folders will the controller look backward for the success check. The controller could check several times for each folder to make sure the success file is generated. Defualt is 6-->
    <property name="successCheckCount" value="6" />
    <!-- [Optinal] The name of the success file. Defualt is '_SUCCESS' -->
    <property name="successFileName" value="_SUCCESS" />
    <!-- [Required] The total topics the controller need to go through when it checks success of each folder. -->
    <property name="totalTopics">
        <list>
            <value>topic1</value>
            <value>topic2</value>
        </list>
    </property>
    <!-- [Required] The total data centers the controller need to go through when it checks success of each folder. -->
    <property name="totalDataCenters">
        <list>
            <value>dc1</value>
            <value>dc2</value>
        </list>
    </property>
</bean>
```

### Specify a progress store
A progress store is a shared storage that different nodes can use to coordinate the completion of each folder. The progress controller from each node stores key messages in the store, to decide if a folder is completed. It can also be used to store the stats of each file.
Jetstream provides a build-in progress store - ZkProgressStore. It uses Zookeeper as the shared storage. You can implement their own store if you want.
This is the spring configuration to specify a progress store.
```xml
<bean id="yourProgressStore"
    class="com.ebay.jetstream.event.processor.hdfs.progress.ZkProgressStore">
    <!-- [Required] The host of the zookeeper. -->
    <property name="zkHosts" value="127.0.0.1:2181" />
    <!-- [Optinal] Connection timeout configuration of zookeeper connection. Default is 20000. -->
    <property name="connectionTimeoutMs" value="20000" />
    <!-- [Optinal] Connection timeout configuration of zookeeper connection. Defualt is 30000. -->
    <property name="sessionTimeoutMs" value="30000" />
    <!-- [Optinal] Retry times when zookeeper errors happens. Default is 3 -->
    <property name="retryTimes" value="3" />
    <!-- [Optinal] Sleep time between each retries when zookeeper error happens. Default is 30000. -->
    <property name="sleepMsBetweenRetries" value="30000" />
</bean>
```

### Specify a progress controller
This is the spring configuration to specify a progress controller.
```xml
<bean id="yourProgressController"
    class="com.ebay.jetstream.event.processor.hdfs.progress.TimeBasedProgressController">
    <property name="config" value="yourTimeBasedProgressControllerConfig" />
    <property name="store" value="yourProgressStore" />
    <property name="hdfs" value="yourHdfsClient" />
</bean>
```

Now you have completed the configuration for a progress controller. Please notice that the progress controller only controls when to move to the next folder. About when to close a file and start a new one. It's controlled by the upstream batch inbound channel. It's related to the offset commit. When the channel wants to commit the offset it calls the onStreamTermination of the HdfsBatchProcessor. Then the HdfsBatchProcessor ends a file and start a new one. 

## Specify your event writer factory
An EventWriter is used to write a JetstreamEvent into the output stream of the HDFS file. It's an extensible interface for the user to decide their own transformation and serialization logics. 
Jestream provides build-in EventWriters for text file, sequence file and avro files. To use these build-in writers, you just need to provide EventTransformers to transform the Jestream event to the right format. The writers will do the serialization for you.

#### TextEventWriterFactory
TextEventWriterFactory save the data as text files. Here is an example of using it. 
```xml
<bean id="yourEventWriterFactory"
    class="com.ebay.jetstream.event.processor.hdfs.writer.TextEventWriterFactory">
    <property name="transformer" ref="yourEventTransformer"></property>
</bean>
```
You need to specify a EventTransformer implementation which transforms a Jestream event to a String.

#### SequenceEventWriterFactory
SequenceEventWriterFactory loads the data into sequence files. Here is an example of using it.
```xml
<bean id="yourEventWriterFactory"
    class="com.ebay.jetstream.event.processor.hdfs.writer.SequenceEventWriterFactory">
    <!-- [Required] Link to the HdfsClient. The configuration of the HdfsClient can be used to created the sequence file. -->
    <property name="hdfs" ref="yourHdfsClient"></property>
    <!-- [Optional] Full class name of your key class. Default is org.apache.hadoop.io.NullWritable -->
    <property name="keyClassName" value="your.key.class"></property>
    <!-- [Optional] Full class name of your value class. Default is org.apache.hadoop.io.Text -->
    <property name="valueClassName" value="your.value.class"></property>
    <!-- [Optional] Link to the transformer which transforms the JestreamEvent to the keyClassName. Default is a transformer which always returns NullWritable -->
    <property name="keyTransformer" ref="yourKeyTransformer"></property>
    <!-- [Optional] Link to the transformer which transforms the JestreamEvent to the valueClassName. Default is a JsonEventTransformer -->
    <property name="valueTransformer" ref="yourValueTransformer"></property>
    <!-- [Optional] Compression type of the sequence file. Can be 'NONE', 'RECORD' or 'BLOCK'. Default is 'NONE' -->
    <property name="compressionType" ref="NONE"></property>
</bean>
```

#### GenericAvroEventWriterFactory
GenericAvroEventWriterFactory loads the data into avro files using the generic api that avro provides.
```xml
<bean id="yourEventWriterFactory"
    class="com.ebay.jetstream.event.processor.hdfs.writer.GenericAvroEventWriterFactory">
    <!-- [Required] Link to the transformer which transforms the JestreamEvent to avro GenericRecord. -->
    <property name="transformer" ref="yourEventTransformer"></property>
    <!-- [Optional] Content of the avro schema. One of 'schemaContent' or 'schemaLocation' should be specified. -->
    <property name="schemaContent" value="your schema content"></property>
    <!-- [Optional] Location of the avro schema file in the class path. If 'schemaContent' is specified then schemaLocation is ignored. -->
    <property name="schemaLocation" value="your.key.class"></property>
    <!-- [Optional] Codec that used to create the avro writer. Default is deflate -->
    <property name="codec" value="deflate"></property>
    <!-- [Optional] Only used when the codec is deflate. -->
    <property name="codecLevel" ref="-1"></property>
</bean>
```

#### SpecificAvroEventWriterFactory
SpecificAvroEventWriterFactory loads the data into avro files using the specific api that avro provides.
```xml
<bean id="yourEventWriterFactory"
    class="com.ebay.jetstream.event.processor.hdfs.writer.SpecificAvroEventWriterFactory">
    <!-- [Required] Full class name of your specific avro class. E.g. the code gen class of avsc.-->
    <property name="className" ref="your.specific.avro.class"></property>
    <!-- [Required] Link to the transformer that transforms the JestreamEvent to the class your specified-->
    <property name="transformer" ref="yourEventTransformer"></property>
    <!-- [Optional] Content of the avro schema.-->
    <property name="schemaContent" value="your schema content"></property>
    <!-- [Optional] Location of the avro schema file in the class path. If 'schemaContent' is specified then schemaLocation is ignored. -->
    <property name="schemaLocation" value="your.key.class"></property>
    <!-- [Optional] Codec that used to create the avro writer. Default is deflate -->
    <property name="codec" value="deflate"></property>
    <!-- [Optional] Only used when the codec is deflate. -->
    <property name="codecLevel" ref="-1"></property>
</bean>
```
If none of 'schemaContent' and 'schemaLocation' is specified. It will try to call the getClassSchema of your avro class.

## Specify your FileNameResolver
You need a FileNameResolver to generate the file names for each tmp file and each output file. Jetstream provides a default one to generate file names like:
tmp file: prefix-topic-partition-startOffset.tmp
output file: prefix-topic-partition-startOffset-endOffset.suffix
```xml
<bean id="yourFileNameResolver"
    class="com.ebay.jetstream.event.processor.hdfs.DefaultFileNameResolver">
    <!-- [Optional] Default is ''. -->
    <property name="fileNamePrefix" value=""></property>
    <!-- [Optional] Default is ''. -->
    <property name="fileNameSuffix" value=".avro"></property>
</bean>
```

## Specify your HdfsBatchProcessor
Here is the spring configuration to specify your HdfsBatchProcessor
```xml
<bean id="yourHdfsBatchProcessor"
    class="com.ebay.jetstream.event.processor.hdfs.HdfsBatchProcessor">
    <property name="config" value="yourHdfsBatchProcessorConfig"></property>
    <property name="hdfs" value="yourHdfsClient"></property>
    <property name="progressController" value="yourProgressController"></property>
    <property name="writerFactory" value="yourEventWriterFactory"></property>
    <!-- [Optional] Similar as writerFactory, used to generate the error file. Default is an SequenceEventWriterFactory with all default configuration -->
    <property name="errorWriterFactory" value="yourErrorEventWriterFactory"></property>
    <property name="fileNameResolver" value="yourFileNameResolver"></property>
</bean>
```