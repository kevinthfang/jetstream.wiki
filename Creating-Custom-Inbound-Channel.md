We will start with showing you how to build an InboundChannel called SampleInboundChannel. All InboundChannel implementations must extend a framework provides class named **AbstractInboundChannel**. Follow along the code attached below. The comments tell you all you need to know.

[[images/inboundchannel.png|width=200px]]
[[images/inbound-address.png|align=right|width=200px]]

The Spring Bean definition and wiring for these two beans is shown below

```xml
<bean id="SampleInboundChannelBinder" scope="singleton"
	class="com.ebay.jetstream.event.support.channel.ChannelBinding">
	<property name="channel" ref="sampleinboundchannel" />
</bean>

<bean id="sampleinboundchannel"
		class="com.ebay.jetstream.samples.SampleChannel">
	<property name="address" ref="SampleChannelAddress" />
	<property name="eventSinkList" ref="sampleinboundchannelsinks" />
</bean>

<bean id="sampleinboundchannelsinks" class="com.ebay.jetstream.event.EventSinkList">
	<property name="sinks">
		<list>				
			<ref bean="somebeanthatisasink" />		
		</list>
	</property>
</bean>	

<bean id="SampleChannelAddress"	class="com.ebay.jetstream.samples.SampleChannelAddress">
	<property name="addresses">
		<list>
			<value>someaddress</value>
		</list>
	</property>
</bean>

```


* [Next : Creating custom Outbound Channel>>>](../wiki/Creating-custom-Outbound-Channel)