Finally we will illustrate how to build a custom processor. An Event Processor implementation class must extend [AbstractEventProcessor](../wiki/AbstractEventProcessor). In most cases, direct inheritence will be sufficient, but if a worker queue is required, you may [extend AbstractQueuedEventProcessor](../wiki/AbstarctQueuedEventProcessor) to leverage some provided queueing features.

1. [AbstractEventProcessor](../wiki/AbstractEventProcessor)
2. [AbstarctQueuedEventProcessor](../wiki/Create-a-SampleProcessor-using-AbstarctQueuedEventProcessor)