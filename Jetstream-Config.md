There are 2 types of configuration data.

    Static config
    Dynamic config

STATIC CONFIG

Jetstream application gets wired at runtime by the spring container. Spring container requires the wiring specification to be specified as XML document. This is made available through static configuration.

Static config is either sourced from the class path or file path.

Configuration in file path supersedes configuration in class path for the same bean in given application.

All Jetstream applications need to set JETSTREAM_HOME environment variable to specify the configuration directory for the application.

For example :

JETSTREAM_HOME = C:\Users\nmayakuntla\rtbd\js-16th\Jetstream\realtimedefender\buildsrc

Jetstream will look for "JetstreamConf" directory and then load all the xml files from that directory.

DYNAMIC CONFIG

Jetstream allows dynamic configuration for beans, config that can be changed at runtime.

Dynamic config simplifies and facilitates the following

    Bean config can be deployed in multiple applications.
    Bean can have application specific configuration
    Bean can also have data center specific configuration per application
    Bean can also have node specific configuration per application
 

Logical Model is 

![Logical Model](https://github.scm.corp.ebay.com/JetstreamStage/Jetstream/raw/master/documents/images/configuration-logical-model.jpg)

In this model if configuration for a particular version of a bean for a particular app needs to be applied, the application will look for bean in this order: local/node, data center and global scope.

If local/node scope  is provisioned, it is applied. If node is not specified, then it will lookup data center scope. If this is provisioned then the configuration at the data center scope will be applied. If no configuration is found at the data center scope, then global scope will be looked up for the specified version of config for this bean for the specified application.

If no configuration is found for the specified version of the bean in dynamic configuration repository, it means application does not have any dynamic config.

HOW TO APPLY DYNAMIC CONFIG FOR AN APPLICATION.

Repository for storing bean config is MongoDB database. It is very simple to hook MongoDB as a resource to the application and it can be done by setting MONGO_HOME environment variable.

For example on dev machines

Set MONGO_HOME=mongo://slookupmdbd2.vip.qa.ebay.com:27017/jetstream;mongo://slookupmdbd1.vip.qa.ebay.com:27017/jetstream;mongo://slookupmdbd3.vip.qa.ebay.com:27017/jetstream

What it does is, during application startup bean definitions from MongoDB too will get loaded.

CONFIG UPLOADER TOOL

Jetstream provides config uploader tool application, to upload config bean definition to the repository and the tool also notifies the application about bean change.

When you run the tool, following happens

    Upload the bean to MongoDB database
    Publish a message to application about bean change.
    Application picks the latest bean change from MongoDB database
    Application updates the bean definition to Spring container

RUN THE TOOL

Developers can run the tool from EDE as Java application

    Set MONGO_HOME env variable
    Set JETSTREAM_HOME env variable. It is required to initialize Message Service and message context xml is inside the JetstreamConf directory
    Pass the following program arguments. In this example below, it reads DNSMapFactory bean definition from C:\messagecontext.xml file and uploads it to repository.

               -app=NagaTestApp

               -beandefxml=C:\messagecontext.xml

               -beanid=DNSMapFactory

               -scope=global

               -user=naga

                -version=1.2

       4. Program is in devtools project and the class is com.ebay.jetstream.mongo.tools.ConfigUploaderToMongo

SCOPES:

Local scope
You can apply dynamic config to a specific server(s) using local scop. From the above arguments list, just change the scope to following

-scope=local:appservername

or

-scope=local:appserver1,appserver2

DataCenter scope

You can apply dynamic config to specific datacenter. All the nodes running in the datacenter will pickup the dynamic config update.

-scope=dc:datacentername  ( if the appserver name is server1.slc.ebay.com, you would put the scope as -scope=dc:slc )

or

-scope=dc:datacenter1,datacenter2

 

SCRIPT TO RUN THE TOOL

Jetstream also provides a script to run the tool, script resides in devtools project and the script can be like below

./start.sh -app=rtd -beandefxml=EPL.xml -beanid=EPL -scope=global -user=raji -version=1.2

Details about program arguments to the tool

-app=Jetstream application name that this config bean applies to.

-beandefxml=Config file which contains the bean definition(s).

-beanid=Name of the bean(s) that you want to upload. If the beanid is empty, then it will upload all the bean definitions in the config file.

-scope=You can specify the scope to be either local,global or datacenter

-user=User that you want to associate with the config change

-version=Application version.

Tool automatically increments the bean version in the repository.

DEBUGGING ISSUES

    Check the console log when the tool runs. It outputs the bean definition, version, application details etc
    Check the console log of Jetstream application. You will see bean change event notification along with logs about spring container being updated with the new bean definition.
    Check the CAL logs for any issues in production or QA.