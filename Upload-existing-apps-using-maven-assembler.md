To upload your existing Jetstream application using maven assembler, follow below steps

1. assembly.xml needs to be changed,
 ```xml
         <id>package</id>
         <formats>
                   <format>dir</format>
                   <format>tar</format>
         </formats>
 ```
   
2. Another change in assembly.xml. Add tag under DependencySets---> DependencySet--->:
 ```xml
<outputFileNameMapping>${artifact.artifactId}-${artifact.baseVersion}.${artifact.extension}</outputFileNameMapping>
 ```
    
3. the assembler plugin in pom.xml needs to be changed to:   
 ```xml
<plugin>
     <artifactId>maven-assembly-plugin</artifactId>
         <executions>
               <execution>
                   <phase>package</phase>
                   <id>assembly</id>
                   <goals>
                       <goal>single</goal>
                   </goals>
                   <configuration>
                       <descriptors>
                          <descriptor>assembly.xml</descriptor>
                       </descriptors>
                       <finalName>${project.artifactId}-${project.version}-${buildNumber}</finalName>
                   </configuration>
               </execution>
         </executions>
</plugin>
 ```
   
4. on the pom.xml, add the maven assembler plugin definition and the user just need specified the applicationName and consumerId, choose JDK version.
 ```xml
<plugin>
     <groupId>com.ebay.devex.assembler</groupId>
     <artifactId>assembler-maven-plugin</artifactId>
     <version>3.3.7</version>
     <configuration>
           <stack>generic</stack>
           <manifestVersion>${project.version}_{timestamp}</manifestVersion>
           <applicationName>${project.artifactId}</applicationName>
           <consumerId>urn:ebay-marketplace-consumerid:73c65a63-0b29-48bb-bc21-df5f0702f35d</consumerId>
           <appPackages>
                    <cronusPackage>
                             <name>${project.artifactId}</name>
                             <version>${project.version}_{timestamp}</version>
                             <sources>
                                       <source>${basedir}/target/${project.artifactId}-${project.version}-${buildNumber}-package/${project.artifactId}-${project.version}-${buildNumber}</source>
                                       <source>${basedir}/cronus/scripts/*</source>
                             </sources>
                    </cronusPackage>
           </appPackages>
           <additionalPackages>
                    <cronusPackage>
                             <name>JDK</name>
                             <version>1.7.25_SUN_x64</version>
                    </cronusPackage>
           </additionalPackages>
     </configuration>
</plugin>
 ```
   
5. update **maven-jar-plugin** version in your pom
 ```xml
<groupId>org.apache.maven.plugins</groupId>
<artifactId>maven-jar-plugin</artifactId>
<version>2.4</version>
 ```

6. Update **useUniqueVersions** tag to **false** inside artifact *maven-jar-plugin*. It will look like below after the change:
 ```xml
<archive>			<!-- Manifest specific configuration -->
	<manifest>		<!-- Classpath is added to the manifest of the created jar file. -->
		<addClasspath>true</addClasspath>	<!-- Configures the classpath prefix. This configuration option is used to specify that all needed libraries are found under lib/ directory. -->
		<useUniqueVersions>false</useUniqueVersions>
		<classpathPrefix>lib/</classpathPrefix>	<!-- Specifies the main class of the application -->
		<mainClass>${jetstream.app.mainClass}</mainClass>
	</manifest>
</archive>
 ```

7. Add below section in your **settings.xml**:
 ```xml
<!--For maven assembler deploy -->
<pluginRepository>
   <id>releases</id>
   <url>http://nxraptor/content/repositories/releases</url>
   <releases>
            <enabled>true</enabled>
   </releases>
   <snapshots>
            <enabled>false</enabled>
   </snapshots>
</pluginRepository>
 ```
   
8. Replace **install** script inside cronus/scripts with this [install](https://github.corp.ebay.com/Jetstream/JetStreamArchetype/raw/master/jetstream/src/main/resources/archetype-resources/cronus/scripts/install) script.
   
9. Replace **startup** script inside cronus/scripts with this [startup](https://github.corp.ebay.com/Jetstream/JetStreamArchetype/raw/master/jetstream/src/main/resources/archetype-resources/cronus/scripts/startup) script.