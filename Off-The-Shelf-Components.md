Jetstream provides several Off the shelf components that are listed below. You can wire them together to build your own Jetstream Applications.

* [InboundMessageChannel] (../wiki/InboundMessageChannel) - A channel for receiving Jetstream Events over Jetstream Cluster Messaging
* [OutboundMessageChannel] (../wiki/Outbound-Message-Channel) - A channel for publishing Jetstream Events over Jetstream Cluster Messaging
* [EsperProcessor](https://github.com/pulsarIO/jetstream-esper/wiki) - A Processor implementation that wraps Esper.
* [RateLimiterProcessor](../wiki/RateLimiterProcessor) - A rate limiting processor that uses frequency estimation technique to limit the event rate in an application instance to a provisioned value.
* [InboundFileChannel](../wiki/InboundFileChannel) - A Channel implementation to consume Jetstream Events from a CSV file and play that at provisioned rates.
* [OutboundFileChannel](../wiki/Outbound-File-Channel) - A Channel implementation to collect and persist Jetsteam Event in to a CSV file.
* [InboundKafkaChannel](../wiki/Kafka-to-Jetstream) - A Channel implementation that listens to Jetstream Events from Kafka queues.
* [OutboundKafkaChannel](../wiki/OutboundKafkaChannel) - A Channel implementation that listens to Jetstream Events from Kafka queues.
* [RoundRobinLoadbalancer](../wiki/RoundRobinLoadBalancer) - A load balancer for distributing events among its sinks in a round robin manner 
* [PartitionedLoadbalancer](../wiki/PartitionedLoadBalancer) - A load balancer for distributing events among its sinks by creating partitioning of event stream by using one or more event fields











