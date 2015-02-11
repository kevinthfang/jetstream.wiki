Jetstream has a demo application checked in to GIT repo under jetstreamsimulator project. The purpose of this application is to demonstrate the capabilities of the Jetstream framework. It is also a showcase for some of the components already built using the framework. 

You can quickly [**Download**](https://ebay.box.com/s/4rq0dpsdwkf0vfafe3nh) and run the demo. Before you do that please read through the rest of this section which provides you an overview of the demo. 

Once you download and explode the tarball, step in to the folder named **jetstreamdemo-1.1.0-SNAPSHOT-20130516091940 **and execute the script named **rundemo.bat** on **Windows** and **rundemo_osx.sh** on **MAC**. This will launch Zookeeper, publisher, eventrouter and subscriber applications in seperate shells. 

The [Publisher](https://github.scm.corp.ebay.com/JetstreamStage/Jetstream/wiki/Running-the-demo#publisher) will start sending simulated events which will travel through the [Eventrouter](https://github.scm.corp.ebay.com/JetstreamStage/Jetstream/wiki/Running-the-demo#eventrouter) application in to the [Subscriber](https://github.scm.corp.ebay.com/JetstreamStage/Jetstream/wiki/Running-the-demo#subscriber). The console of the subscriber will show a scrolling output showing users who are identified as abusive users. The user's ip address, total cost over a 10 sec window and a resource are shown on the console. 

## Demo Overview

This demo simulates users accessing 3 resources vix. Catalog, description and title. This demo monitors a user's usage of the resource both in terms of cost and rate.  It identifies users who cross thresholds for both rate and cost.

For this demo an application class named StreamProcessorSimulatorApp is created.

We have created 3 containers named "[Publisher](https://github.scm.corp.ebay.com/JetstreamStage/Jetstream/wiki/Running-the-demo#publisher)", “[Eventrouter](https://github.scm.corp.ebay.com/JetstreamStage/Jetstream/wiki/Running-the-demo#eventrouter)" and  “[Subscriber](https://github.scm.corp.ebay.com/JetstreamStage/Jetstream/wiki/Running-the-demo#subscriber)". for the demo. Each of these containers runs in a separate JVM. 

The pipeline definition for each of these containers is defined in the following folders 

* Jetstream\jetstreamsimulator\buildsrc\Publisher\JetstreamConf
* Jetstream\jetstreamsimulator\buildsrc\Subscriber\JetstreamConf
* Jetstream\jetstreamsimulator\buildsrc\EventRouter\JetstreamConf

You can follow along by checking out the wiring and messagecontext files  in each of these folders.
 
![demopipeline](https://github.scm.corp.ebay.com/JetstreamStage/Jetstream/raw/master/documents/images/demopipeline.jpg)

As shown in the diagram the pipeline extends from Publisher container to eventrouter container to Subscriber container traversing several stages in the process. 

## Publisher

The Publisher container is wired to have EventGenerator as the first stage followed by OutboundMessageChannel stage. EventGenerator stage generates events containing a payload as shown below:

<table>
<tr><th>Key</th><th>Type</th></tr>
<tr><td>Id</td><td>Long</td></tr>
<tr><td>host</td><td>Integer</td></tr>
<tr><td>cguid</td><td>String</td></tr>
<tr><td>uid</td><td>String</td></tr>
<tr><td>ip</td><td>String</td></tr>
<tr><td>cost</td><td>Integer</td></tr>
<tr><td>rid</td><td>Integer</td></tr>
</table>

EventGenerator is wired to send the events it produces to OutboundMessageChannel stage. The OutboundMessageChannel stage is provisioned to send events on topic “Rtbdpod.ER/rtdEvent” using round robin event scheduler. 

## EventRouter

InboundMessageChannel stage subscribes to events on topic “Rtbdpod.ER/rtdEvent”.  Events published by the OutboundMessageChannel in the Publisher container will be received by the InboundMessageChannel in the EventRouter container. This stage feeds events received by it to the EsperProcessor stage. The EsperProcessor stage executes business logic written in a language called EPL. One can use [these annotations](https://github.scm.corp.ebay.com/JetstreamStage/Jetstream/wiki/Esper-Annotations) in Esper. 


## Subscriber

The InboundMessageChannel is provisioned to subscribe to topic “Rtbdpod.RTD/rtdEvent”. This way all events published by the OutboundMessageChannel stage in the EventRouter container are received by this stage. The events received by the InboundMessageChannel are forwarded to the EsperProcessor stage. The EsperProcessor executes business logic written in EPL. 

The selected tuples are then sent to the stage named ConsoleLogger which is directly connected to the EsperProcessor stage.

```sql
INSERT INTO CatalogCostOffender SELECT istream final, ip, sum(cost) AS total_cost, 'Catalog' AS resource_name FROM RTD.win:time(10 sec) where rid="Catalog" group by ip having sum(cost) > 6 output last every 1 second;

@OutputTo("ConsoleLogger") SELECT final, ip, total_cost, resource_name FROM CatalogCostOffender;
```
The EPL is written to monitor and aggregate the cost tuple in the stream for a given resource  and ip over a 10 sec rolling window. It also monitors the rate at which an ip is accessing a resource. If the rate or aggregated cost exceeds a specified threshold then the ip is inserted to one of the offender streams.  The output of the offender streams is rate limited so that it only outputs every 1 sec. 



When you build the project you will find a tar ball in the subfolder named target  which looks like this jetstreamdemo-1.0.1-SNAPSHOT-20130506120552-bin.tar.gz. The timestamp will be different in the package name.

[**Running Demo Applications in Eclipse**](https://github.scm.corp.ebay.com/JetstreamStage/Jetstream/wiki/Running-Demo-Application-within-Eclipse)
