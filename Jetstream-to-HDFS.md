![Overview](../wiki/images/jestream_hdfs_flow.png?raw=true)

Jetstream provides HdfsBatchProcessor to support the capabilities of loading data to Hadoop HDFS.

HdfsBatchProcessor is an implementation of AbstractBatchEventProcessor {{link}}, which supports the full capability of the Jetstream batch processing. For the details of the batch processing please goto this {{link}} page. HdfsBatchProcessor loads the data from different partitions into different files in HDFS. It provides several extension points to let the user control how to oganize the folder structure in HDFS, what's the format of the data in HDFS, how to convert from the Jetstream event to that format, etc.

The HdfsBatchProcessor can be linked to a batch inbound channel. The batch inbound channel is the source of the data that can be loaded to HDFS. A typical batch inbound channel is the InboundKafkaChannel, which consumes data from Kafka. For the details of InboundKafkaChannel, please goto this {{link}} page.

# Capabilities
* **No Data Loss**. HdfsBatchProcesser takes the at-least-once strategy to load the data. It only commits the offset of the upstream channel when it successfully end a file. If any exeption or and rebalance happens. The offset will not be committed. So that the missed events could be resent.
* **Avoid duplication**. HdfsBatchProcessor has 2 features to avoid the duplication. One is that it writes the data to a tmp file and rename the file to the dest file only before the offset commit. Another is that it checks the offset of each event and try to avoid the duplicated offsets.
* **Extensible progress control**. The HdfsBatchProcessor isolates the progress control (when to start/end a folder, how to mark a folder as completed, how to orginize the stats, etc.) apart from the data loading. So that the user can implemetes their own way to organize the folders and stats.
* **Extensible event transformation**. The HdfsBatchProcessor provides and extensible way to let the user control how to transform the jetstream event to the destination data format. It provides some build-in ones like text, sequence file and avro transformations.

# How to use it.
