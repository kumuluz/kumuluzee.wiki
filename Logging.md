# Logging

KumuluzEE provides logging support with default/internal logger implemented with java.util.logging (since version 2.4.0) and via kumuluzee-logs extensions (curently Log4j2 extension is available). Below you will find the description of all the main features and the instructions on how to configure logging.

## Logging with default/internal logger implemented with java.util.logging

To start logging with default/internal logger no additional dependencies are needed. By default java.util.logging uses configuration properties file from JRE located in JRE_DIRECTORY/lib/logging.properties. The configuration for java.util.logging can be changed in the logging.properties file or can be provided in another file by adding the system propery **-Djava.util.logging.config.file** and providing the path to the file. The system property can be provided when running the application:
    ```bash
    $ java -Djava.util.logging.config.file=<path>/kumuluzee-samples/kumuluzee-logs-simple/src/main/resources/logging.properties -cp target/classes:target/dependency/* com.kumuluz.ee.EeApplication
    ```
    
    in Windows environment use the command
    ```batch
    java -Djava.util.logging.config.file=<path>\kumuluzee-samples\kumuluzee-logs-simple\src\main\resources\logging.properties -cp target/classes;target/dependency/* com.kumuluz.ee.EeApplication
    ```