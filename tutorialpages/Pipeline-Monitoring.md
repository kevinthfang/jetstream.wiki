Jetstream offers REST interfaces for monitoring pipelines. All components must implement the Monitorable interface as shown below

```java
public interface Monitorable {
	long getTotalEventsReceived();
	long getTotalEventsSent();
	long getTotalEventsDropped();
	long getEventsReceivedPerSec();
	long getEventsSentPerSec();
	long getTotalPauseCount();
	long getTotalResumeCount();
		
}
```
Framework provides a LongCounter and LongEWMACounter. We recommend that all per sec counters must use LongEWMACounter which maintains an exponentially weighted moving average over a 60 sec moving window. These counters are already used by the AbstractEventProcessor, AbstractInboundChannel and AbstractOutboundChannel classes. These classes provide the following methods for incrementing the counters. You need to invoke the increment methods approrpiately. 

The following code shows how to use these counters

```java
    public sendEvent(JetstreamEvent event) {

       incrementEventsReceived();

       // process event here


        try {

            fireSendEvent(event); // pass event downstream
            incrementEventsSent();
        } catch (Throwable t) {

            incrementEventsDropped();
        }
    }

```

 
All components must annotate the class with a @ManagedResource annotation as shown below 

```java
@ManagedResource(objectName = "Event/Channel", description = "SampleChannel")
public class SampleInboundChannel extends AbstractInboundChannel {
```

This annotation declares to the Management subsystem that the stats for this bean must be placed in the folder named "Event/Channel"

Next register with the Management subsystem. You should register with the Management subsystem once all your properties have been set. The best place to do this is in the afterPropertiesSet() method for processor imnplementations. For channels register in the open() method.

```java
        @Override
	public void afterPropertiesSet() throws Exception {
		// This will be called by spring framework after all properties have been set
                // for this class

                
                 // bind this bean to the stats folder.
                 Management.addBean(getBeanName(), this);		
                              
	}
```


The "getBeanName()" method returns the bean id provisioned in the Spring bean definition file. All the properties that have a public getter method will be invoked by the Management system while servicing a REST call to fetch stats for your component.

If you want to invoke one of your methods through the REST interface, you should annotate the method with the "@ManagedOperation" annotation as shown below


```java
   @ManagedOperation
   public void resetStats() {

      // reset counters here

   }
```

Some time you might not want to show a property in the Monitoring page even though you have declared the getter method public. In such a case you can use the @Hidden annotation to hide the property from being shown.

```java

   @Hidden
   public long getSomeCount() {

       retunr someCount;
   }
```

Other than this no special coding is required to source the stats from each of your components. You will have to implement the harvesting of stats.
 

The monitoring page containing the root stats folder is shown below

![root folder](https://github.scm.corp.ebay.com/JetstreamStage/Jetstream/raw/master/documents/images/monitoringroot.jpg)


Sample monitoring page is shown below

![Sample Monitoring](https://github.scm.corp.ebay.com/JetstreamStage/Jetstream/raw/master/documents/images/imcmonitoringpage.jpg)


A sample monitoring page showing all the managed operation is shown below. In order to see this one has to select html rendering.

![monitoring operations](https://github.scm.corp.ebay.com/JetstreamStage/Jetstream/raw/master/documents/images/invokingoperations.jpg)


The REST interfaces makes it very easy to pull counters from a bash script and aggregate the same. Here's an example of a bash script showing how to use the REST interface to fetch the stats, scrape the page, aggregate the counts across the cluster and display the aggregate on console.

```text
#!/bin/bash

count=1
done=0
path=/Event/Channel/InboundMessages?\$format=xml
urls=(http://phx7b01c-67e9.stratus.phx.ebay.com:9999 \
http://phx7b01c-0a6d.stratus.phx.ebay.com:9999 \
http://phx7b01c-94be.stratus.phx.ebay.com:9999 \
http://phx7b02c-a1d2.stratus.phx.ebay.com:9999 \
http://phx8b03c-c89c.stratus.phx.ebay.com:9999 \
http://phx7b02c-dbd7.stratus.phx.ebay.com:9999 \
http://phx8b03c-d0a4.stratus.phx.ebay.com:9999 \
http://phx7b01c-441f.stratus.phx.ebay.com:9999 \
http://phx8b03c-1eb1.stratus.phx.ebay.com:9999 \
http://phx7b02c-bb0f.stratus.phx.ebay.com:9999 \
http://phx8b03c-69b4.stratus.phx.ebay.com:9999 \
http://phx7b02c-1add.stratus.phx.ebay.com:9999 \
http://phx7b02c-77b2.stratus.phx.ebay.com:9999 \
http://phx7b02c-054b.stratus.phx.ebay.com:9999 \
http://phx7b01c-3f42.stratus.phx.ebay.com:9999 \
http://phx7b01c-c59d.stratus.phx.ebay.com:9999 \
http://phx7b02c-0467.stratus.phx.ebay.com:9999 \
http://phx7b02c-835a.stratus.phx.ebay.com:9999)


while [ $count -gt 0 ]
do

aggregatepersec=0
  j=0
  for i in ${urls[@]}; do

    msgsrcvdpersec=`curl -s {$i}$path | grep EventsReceivedPerSec | cut -d '>' -f2  | cut -d '<' -f1`
    msgsrcvdpersec="${msgsrcvdpersec//$'\n'/$'-'}"
    msgsrcvdpersec=`echo "$msgsrcvdpersec" | tr -s " " | cut -d '-' -f1`

    aggregatepersec=$(( msgsrcvdpersec + aggregatepersec ))

    echo "msgs rcvd for  {$i} = $msgsrcvdpersec"
done
    echo "aggregate msgs rcvd per sec = $aggregatepersec"
    sleep 20
done
echo Finished


```
