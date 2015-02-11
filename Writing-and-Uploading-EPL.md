### Esper and EPL

Esper is an open-source event processing engine and EPL is language used to tell Esper how to process the event streams.  Where messaging is at the heart of Jetstream clustering, Esper and EPL are at the heart of each individual Jetstream node, providing the logic to the pipeline.

Documenting Esper is far beyond the scope of this document, but the complete and official documentation for Esper and EPL is located at [Esper 4.9.0 Documentation](http://esper.codehaus.org/esper-4.9.0/doc/reference/en-US/html_single/index.html).  The following pertains to the Jetstream/Esper integration.

### Esper Setup

Each Esper processor in a pipeline requires configuration, EPL, and the processor definition itself.  Esper has many configuration options, among these is the definition of expected event structure. In order for Esper to efficiently process events, it must know something about them in advance.  Jetstream uses Map-based events, which provides the best balance between user flexibility and Esper efficiency. In the following sections, you will add and configure an EsperProcessor component into your pipeline.

#### EsperProcessor

Add an EsperProcessor node to your wiring.xml file as follows:
```xml
	<bean id="TutorialEsperProcessor" 
			class="com.ebay.jetstream.event.processor.esper.EsperProcessor">
		<property name="esperEventListener" ref="EsperEventListener" />
		<property name="configuration" ref="TutorialEsperConfiguration" />
		<property name="epl" ref="TutorialEPL" />
		<property name="eventSinkList" ref="TutorialEsperSinks" />
	</bean>
	
	<bean id="TutorialEsperSinks" class="com.ebay.jetstream.event.EventSinkList">
		<property name="eventSinks">
			<list>
				<ref bean="OutboundMessages" />
			</list>
		</property>
	</bean>

	<bean id="EsperEventListener"
		class="com.ebay.jetstream.event.processor.esper.EsperEventListener">	
	</bean>
```

**TutorialEsperProcessor**
* esperEventListener - Reference to the EsperEventListener bean that receives EPL output.
* configuration - Reference to the EsperConfiguration bean that contains configuration of the Esper engine.
* epl - Reference to the bean that contains the actual EPL statements to be executed by Esper.
* eventSinkList - The list of sinks available to the EsperProcessor, standard pipeline flow.  below.

**TutorialEsperSinks**
* eventSinks - The list of downstream sinks available to the EsperProcessor.  The EsperProcessor sends events to its sinks a little differently than other components, however.  Instead of forwarding events to every sink, annotations in the EPL gives you control over which sinks are notified when each EPL statement fires.  Details on Jeststream's EPL annotations are included further 

**EsperEventListener**

This tells Esper create an instance of com.ebay.jetstream.event.processor.esper.EsperEventListener to handle events fired from EPL statements. 

#### EsperConfiguration

The following configuration options are only a subset of everything that is tunable, but kept simple for instructional purposes.  See documentation pages for each individual component for all possible settings [link placeholder]

Add an EsperConfiguration node to your wiring.xml file as follows:
```xml
	<bean id="TutorialEsperConfiguration" class="com.ebay.jetstream.event.processor.esper.EsperConfiguration">
		<property name="declaredEvents" ref="TutorialEventDefinition" />
		<property name="queueSizeLimit" value="30000000" />
		<property name="executionLogging" value="true" />
	</bean>
```

* declaredEvents - Reference to the event definition(s), shown in the following section.
* queueSizeLimit - The maximum number of events that can wait in queue before dropping.
* executionLogging - Enables Esper's built-in @Audit annotation for debugging.

#### Declare Events

Add an TutorialEventDefinition node to your wiring.xml file as follows:
```xml
	<bean id="TutorialEventDefinition" 
		class="com.ebay.jetstream.event.processor.esper.EsperDeclaredEvents">
	
		<property name="eventTypes">
			<list>
				<bean class="com.ebay.jetstream.event.processor.esper.MapEventType">
					<property name="eventAlias" value="RawEvent"/>
					<property name="eventFields">
						<map>
							<entry key="D1" value="java.lang.Long"/>
							<entry key="D2" value="java.lang.String"/>
							<entry key="D3" value="java.lang.String"/>
							<entry key="D4" value="java.lang.String"/>
							<entry key="D5" value="java.lang.Integer"/>
							<entry key="D6" value="java.lang.String"/>
						</map>
					</property>
				</bean>
			</list>
		</property>
	</bean>
```

The above event declaration tells Esper that it can expect events to arrive on an event stream called "RawEvent", and RawEvent events will be Map events with a field called "id" of type java.Lang.Long, field "cguid" of type java.lang.String, etc,.

This formal event declaration is required for each event type that will arrive into the Esper processor.  Event streams that are declared within EPL with "INSERT INTO" statements do not need to be declared in advance.

Note that the property `<property name="declaredEvents" ref="TutorialEventDefinition" />` in the TutorialEsperConfiguration bean correlates to `<bean id="TutorialEventDefinition"...` in the second bean definition, making "TutorialEventDefinition" a child of the "TutorialEsperConfiguration" bean.

#### EPL

EPL is how logic is implemented in an EsperProcessor.  This section is not intended to document EPL, but will provide a working sample along with an explanation of what it does.

Add the following to your wiring xml:

```xml
  <bean id="TutorialEPL" class="com.ebay.jetstream.event.processor.esper.EPL">
     <property name="statementBlock">
      <value>
        <![CDATA[

		/* the following EPL shows mutating, filtering and routing */
                INSERT INTO STREAMROUTE SELECT D1, D2, D3, D4, RawEvent(D1 in ('2045573','2053742') and Common.isNumeric(D2) and D2 != '0');

                /* The following statements show how to route the results of the evaluation of the 
                   SELECT statement to a sink named "OutboundMessages". Then send the event out on
                   the topics named X.Y/aEvent and X.Y/bEvent to 2 seperate stages listening on this topic.
                    It uses the field named D2 in the STREAMROUTE stream as an affinity key to create
                    stream affinity between the STREAMROUTE stream and one of the nodes in each of the
                    downstream clusters
                */

                @OutputTo(“OutboundMessages")
                @PublishOn(topics="X.Y/aEvent,X.Y/bEvent")
                @ClusterAffinityTag(colname = “D2")
                SELECT * FROM STREAMROUTE;

		/* The following EPL shows how to create multi dimensional aggregates over a time window 
                   The assumption here is that the cluster executing this EPL is sharded on a key D5. */
 
                create context MCContext start @now end after 10 seconds;
                context MCContext
                insert into MetricAggregate select count(*) as count, D1, D2, ‘M1' as metricName from RawEvent(D1 is not null and D2 is not null) group by D1, D2 output snapshot when terminated; 

                /* since the cluster was sharded on key D5 for receiving RawEvent, the metric M1 will be
                   computed on multiple nodes in the cluster. In order to have one aggregate coming out of 
                   the processing stage, it is important to route the MetricAggregate event stream back into
                   the cluster to create a cluster level aggregate. This time the cluster needs to be sharded
                   on an affinity key composed of the fields D1, D2 & M1 in the MetricAggregate stream. The                        
                   following EPL statement shows now to create a new affinity key spanning multiple dimensions
                   in the event. */


                @OutputTo(“OutboundMessages")
                @PublishOn(topics="A.B/AggrEvent")
                @ClusterAffinityTag(dimension=@CreateDimension(name="grpdim", dimensionspan=“D1, D2, M1")) 
                select * from MetricAggregate;  


        ]]>
      </value>
    </property>
  </bean>
```



### Built-in EPL Annotations

Jetstream uses some specialized annotations for EPL which have specific uses.  

Supported annotations are:

* @ClusterAffinityTag(colname="" | @CreatDimension)
This annotation is used to define a field that Jetstream's messaging layer will use to route the event to the next node.   
* * colname:  The specific field to use to calculate cluster affinity
* * @CreateDimension:  This annotation is used to create a multi-field aggregate routing key.
* @CreateDimension(name="", dimensionspan="")
* * name: The name of the dimension
* * dimensionspan:  Comma-delimited list of fields to define the dimension
* @OutputTo("...")
This annotation is used to tell an EPL statement where to send its output.  Its argument is a comma-delimited list of outbound sinks events should post to.  Each sink must be registered as a valid sink in your component wiring file.  An empty argument list may be used to send output to all registered sinks.
* @PublishOn(topics="",urls="")
This annotation is used to tell the messaging layer which topics and/or urls to publish the event on (sub/pub model)
* * topics:  comma-delimited list of topics to publish on
* * urls: comma-delimited list of urls to publish to.

### Creating Custom EPL Annotations

Follow this [page](../wiki/Esper-:-Creating-Custom-Annotations)