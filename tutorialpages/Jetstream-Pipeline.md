In Jetstream you declaratively create a pipeline of channels  and processing stages deployed in a Spring Container hosted in a JVM.  Pipeline defines the direction of data flow. The pipeline  typically has channels wired at ingress and egress and one or more intermediate processing stages. The collection of these connected stages is referred to as a processing cell or a Jetstream application. A replica set of these cells forms a cluster. All cells in a cluster perform the same task achieving parallel processing.  A pipeline can extend to one or more clusters with each cluster performing a different task.  


![jetstreampipelinecluster](https://github.scm.corp.ebay.com/JetstreamStage/Jetstream/raw/master/documents/images/RTDDesign.jpg)


Producing clusters can auto discover consuming clusters. Events are scheduled from producing clusters in to consuming clusters using different event distribution patterns depending on the use case. For example events can be scheduled from the producing cluster to be evenly distributed among all cells in the consumer cluster using a weighted round robin event scheduler. If you are maintaining in-memory aggregates for certain tuples in the event  in the consumer cluster, an affinity between the node and a stream containing the tuple needs to be established.  This can be achieved by either using consistent hashing event scheduler or modulo event scheduler. 
The discovery of consumers is facilitated via point to multipoint messaging provided by the framework. You have 2 choices Viz. IP multicast and Zookeeper. We recommend using Zookeeper in a cloud environment. If you are operating in a development environment you may choose to use IP multicast.  IP multicast is known to be problematic in MAC environment.

![clustercomponents](https://github.scm.corp.ebay.com/JetstreamStage/Jetstream/raw/master/documents/images/clusterconfig.png)

The configuration for the application is sourced from class path, file path and network path. In a development environment you can work out of class path and file path. If your application requires dynamic config then configuration can be sourced from mongo DB. This can be deployed in QA and production environment.
These are the only infrastructure components that are required to run your application in a clustered environment. However if your application writes to or reads from databases  you will have to deploy databases and provision appropriately. 
One can bring up a pipeline of Jetstream clusters with in eclipse.  
No data is stored in Zookeeper. Zookeeper is used mainly to send notifications. Even if we lose the entire Zookeeper ensemble system will continue to run – only new nodes cannot join the cluster. We recommend deploying an ensemble of at least 5 Zookeeper instances in a cloud environment. However in development and QA you might chose to deploy a single zookeeper instance or a smaller ensemble based on the needs. 
