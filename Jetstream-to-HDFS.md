![Overview](../wiki/images/jetstream_hdfs_flow.png?raw=true)

Jetstream provides HdfsBatchProcessor to support the capabilities of loading data to Hadoop HDFS.

HdfsBatchProcessor is an implementation of AbstractBatchEventProcessor {{link}}, which supports the full capability of the Jetstream batch processing. For the details of the batch processing please goto this {{link}} page. HdfsBatchProcessor loads the data from different partitions into different files in HDFS. It provides several extension points to let the user control how to oganize the folder structure in HDFS, what's the format of the data in HDFS, how to convert from the Jetstream event to that format, etc.

The HdfsBatchProcessor can be linked to a batch inbound channel. The batch inbound channel is the source of the data that can be loaded to HDFS. A typical batch inbound channel is the InboundKafkaChannel, which consumes data from Kafka. For the details of InboundKafkaChannel, please goto this {{link}} page.

#Capabilities