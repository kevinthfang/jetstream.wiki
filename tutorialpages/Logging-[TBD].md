Framework provides different logger implementations viz. ConsoleLogger for logging to Console Log4j logger for logging to log4j. You can provision any combination of these. Each logger is provisioned as a Spring bean with appropriate properties set in the Spring Definition file.

This is considered dynamic property and it is a good candidate for dynamic configuration.

Here's a sample of how the loggers can be provisioned as Spring beans

```xml

       <bean id="Logger" class="com.ebay.jetstream.logging.console.ConsoleLogger"
		scope="singleton" lazy-init="false">
		<constructor-arg>
			<props>
				<prop key="logLevel">WARNING</prop>
			</props>
		</constructor-arg>
	</bean>
	
        
If you notice you don't write to a specific logger. Instead you simply log to java.util.Logger and the framework routes the message to one or more injected loggers. 