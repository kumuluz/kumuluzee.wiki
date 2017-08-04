## Uber JAR support - Pack and run microservice as uber JAR

KumuluzEE (since version 2.4) provides support for packing and running microservices as uber JARs. It also includes a Maven plugin that correctly packages the microservice. 

To package a KumuluzEE microservice into an uber JAR, you need to add the following plugin declaration into your 
REST module pom.xml:

```xml
<plugin>
    <groupId>com.kumuluz.ee</groupId>
    <artifactId>kumuluzee-loader-maven-plugin</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <executions>
        <execution>
            <id>package</id>
            <goals>
                <goal>package</goal>
            </goals>
            <configuration>
                <finalName/>
                <outputDirectory/>
            </configuration>
        </execution>
    </executions>
</plugin>
```

#### Goals

* __loader:package__

    Builds an "uber" JAR from the current project

#### Parameters

* __finalName__

    Final name of the generated "uber" JAR.
    
    __Default value is__: `${project.build.finalName}` or `${project.artifactId}-${project.version}`
    
* __outputDirectory__

    Directory containing the generated JAR.
    
    __Default value is__: `${project.build.directory}`


### Run
Start the application using the following command:
```cmd
java -jar ${project.build.finalName}.jar
```
Example:
```cmd
java -jar my-app-1.0.0-SNAPSHOT.jar
```
