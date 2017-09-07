**There is mainly two way to integrate this plugin.**
#### Using pom for fetching dependency from jitpack.io
Use pom based repository for fetching plugin  i.e
1. Add  this in your pom.xml 
```xml
<repositories>
	<repository>
	    <id>jitpack.io</id>
	    <url>https://jitpack.io</url>
	</repository>
</repositories>
```
#### Using proxy repository in private nexus repository


2. If you are using private nexus repository then,<br/>
2.1. Add https://jitpack.io as a new maven2 (proxy) repository in Nexus.<br/>
2.2. Add that repository to Maven-public group.<br/>

#### At last add plugin in your pom.xml
```xml
<plugins>
...
    <plugin>
    	<groupId>com.github.aaabidunique</groupId>
    	<artifactId>dynamic-property-maven-plugin</artifactId>
    	<version>1.0.1</version>
        	<executions>
    			<execution>
    			...
    			</execution>
    		</executions>
	</plugin>
	...
</plugins>
```
 