# Logging

KumuluzEE provides logging support with internal logger (since version 2.4.0) or via kumuluzee-logs extensions (currently Log4j2 and java.util.logging extension are available). Below you will find the description of all the main features and the instructions on how to configure logging.

## Logging with internal logger

To start logging with internal logger implemented by java.util.logging (JUL) no additional dependencies are needed. By default, JUL uses a preconfigured configuration, but can also be changed accordingly to user needs. The configuration file can be provided in by providing the path to the file in the system propery `-Djava.util.logging.config.file`. 

Configuration example (`logging.properties`):
```yaml
# Default global logging level
.level=ALL

# ConsoleHandler definition
handlers=java.util.logging.ConsoleHandler

# ConsoleHandler configuration settings
java.util.logging.ConsoleHandler.level=ALL
java.util.logging.ConsoleHandler.formatter=java.util.logging.SimpleFormatter
```

The system property can be provided when running the application:

    ```bash
    $ java -Djava.util.logging.config.file=<path>/kumuluzee-samples/kumuluzee-logs-simple/src/main/resources/logging.properties -cp target/classes:target/dependency/* com.kumuluz.ee.EeApplication
    ```
    
    in Windows environment use the command
    ```batch
    java -Djava.util.logging.config.file=<path>\kumuluzee-samples\kumuluzee-logs-simple\src\main\resources\logging.properties -cp target/classes;target/dependency/* com.kumuluz.ee.EeApplication
    ```

## Logging with kumuluzee-logs-log4j2 extension

Currently kumuluzee-logs-log4j2 extension is available for logging. To start logging with the extension the following dependencies need to be provided:

```xml
<dependency>
    <groupId>com.kumuluz.ee</groupId>
    <artifactId>kumuluzee-cdi-weld</artifactId>
    <version>${kumuluzee.version}</version>
</dependency>
<dependency>
    <groupId>com.kumuluz.ee.logs</groupId>
    <artifactId>kumuluzee-logs-log4j2</artifactId>
    <version>${kumuluzee-logs.version}</version>
</dependency>
```

In addition to the dependencies, in the directory `resources` the file `log4j2.xml` needs to be created and configured. For example:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Configuration name="customers">
    <Appenders>
        <Console name="console" target="SYSTEM_OUT">
            <PatternLayout pattern="%d %p %marker %m %X %ex %n"/>
        </Console>
    </Appenders>
    <Loggers>
        <Root level="info">
            <AppenderRef ref="console"/>
        </Root>
    </Loggers>
</Configuration>
```

## Logging with kumuluzee-logs-jul extension

Currently kumuluzee-logs-jul extension is available for logging. To start logging with the extension the following dependencies need to be provided:

```xml
<dependency>
    <groupId>com.kumuluz.ee</groupId>
    <artifactId>kumuluzee-cdi-weld</artifactId>
    <version>${kumuluzee.version}</version>
</dependency>
<dependency>
    <groupId>com.kumuluz.ee.logs</groupId>
    <artifactId>kumuluzee-logs-jul</artifactId>
    <version>${kumuluzee-logs.version}</version>
</dependency>
```
The configuration for JUL library will be loaded from the JRE logging.properties file. You can however provide your own logging.properties configuration file and enabling it by providing `-Djava.util.logging.config.file` system property. Sample configuration, which should be in a file named `logging.properties` and located in `src/main/resources`:

```
# Default global logging level
.level=FINER

# ConsoleHandler definition
handlers=java.util.logging.ConsoleHandler

# ConsoleHandler configuration settings
java.util.logging.ConsoleHandler.level=FINER
java.util.logging.ConsoleHandler.formatter=java.util.logging.SimpleFormatter
```

## Features

### Developer logging

To use the developer logging functionality get a new `Logger` instance by using `LogManager`:

```java
private static final Logger LOG = LogManager.getLogger(CustomerResourceSample.class.getName());
```

Logger defines multiple overloaded methods for each logging level (error, warning, info, debug, trace), for example:

```java
LOG.trace("Trace log with String only");
LOG.info("Info log with parameter: {}", someVariable);
LOG.error("Error with exception log", exception);
LOG.error(exception); //exception only
```

### Commons logging

Additional logging and monitoring invocations of external resources, for example databases and services, is available. Resource monitoring allows you to log resource parameters and performance metrics. This functionality is available only through manual invocation of `LogCommons` methods. To use the commons logging functionality get a new `LogCommons` instance by using `LogManager`:

```java
private static final LogCommons LOG = LogManager.getCommonsLogger(CustomerResourceSample.class.getName());
```

Sample code of resource invocation monitoring:

```java
LogResourceContext context = LOG.logResourceStart(
    LogLevel.TRACE,
    CommonsMarker.RESOURCE,
    new LogResourceMessage().enableInvoke(invokeMessage).enableMetrics());

//...Read resource by id

logCommons.logResourceEnd(context);
```

In the sample above we invoke `logResourceStart` method, with parameters:
* LogLevel, which specifies different log levels (TRACE, ERROR, DEBUG...).
* Marker, which is an enum, implementing interface `com.kumuluz.ee.logs.markers.Marker`. You should implement Markers according to your needs.
* New `LogResourceMessage` instance, where we set the invocation message (see below) and enable metrics monitoring.

`logResourceStart` method returns `LogResourceContext` instance, which passes relavant information for logging end of resource invocation.

`InvokeMessage` variable is an instance of `com.kumuluz.ee.logs.messages.ResourceInvokeLogMessage` interface and therefore must implement a method which returns a Map (`Map<String, String>`) of parameters. For example, the SimpleLogMessage could be used to populate the Map the in the following way:

```java
SimpleLogMessage invokeMessage = new SimpleLogMessage();
invokeMessage.setMessage("Invocation of database resource");
invokeMessage.setFields(new HashMap<>());
invokeMessage.getFields().put("userId", "d3ec0cc3-99be-45c1-9b94-bfbef144661d");
```

### JAX-RS method entry and exit logging

Additional common logging is available through `LogCommons` interface, method entry and method exit logging can be used by using `@Log` annotation used at class level or method level or by invoking the methods manually. Resource logging can be used only by manual method invocation.

For using the `@Log` anotation the folowing dependency is needed:
```xml
<dependency>
    <groupId>com.kumuluz.ee</groupId>
    <artifactId>kumuluzee-cdi-weld</artifactId>
    <version>${kumuluzee.version}</version>
</dependency>
```

Example for using `@Log` at Class level:

```java 
@Path("customers")
@Log
public class CustomerResource {
    //Implementation
}
```

You can define additional attributes in `@Log` annotation for monitoring method execution duration and disabling method invocation details. Observe three different possibilities for configuring method entry and exit logging:

```java
@Log
@Log(LogParams.METRICS)
@Log(value = LogParams.METRICS, methodCall = false)
```

## Configuring Kumuluzee-logs extension with config (Consul or ETCD)

Kumuluzee-logs in combination with Kumuluzee-config offers plenty of configuration options which can be specified at startup or when the microservice is already running. The following options are available:
* DEBUG mode
* Config file
* Config file location
* Loggers with names and levels

The options can be enabled:
* at startup in file, Consul or ETCD
* in runtime with Consul or ETCD

### DEBUG mode

Debug mode can be enabled by providing the `kumuluzee.debug` property:

```yaml
kumuluzee:
  debug: true
```

### Config file

Config file can be provided by providing the `kumuluzee.logs.config-file` property:

```yaml
kumuluzee:
  logs:
    config-file: '<?xml version="1.0" encoding="UTF-8"?>
                  <Configuration name="customers">
                      <Appenders>
                          <Console name="console" target="SYSTEM_OUT">
                              <PatternLayout pattern="%d %p %marker %m %X %ex %n"/>
                          </Console>
                      </Appenders>
                      <Loggers>                 
                          <!-- Default logger -->
                          <Root level="info">
                              <AppenderRef ref="console"/>
                          </Root>
                      </Loggers>
                  </Configuration>'
```

### Config file location

Config file location can be provided by providing the `kumuluzee.logs.config-file-location` property:

```yaml
kumuluzee:
  logs:
    config-file-location: /home/kumuluz/kumuluzee-samples/kumuluzee-logs-log4j2/src/main/resources/log4j2.xml
```

At startup if both `kumuluzee.logs.config-file` and `kumuluzee.logs.config-file-location` are provided the `kumuluzee.logs.config-file` will assume priority. When configuring with Consul this is not the case since the last sent value will assume priority.

### Loggers

Logger levels can be configured by providing the `kumuluzee.logs.loggers` property:

```yaml
kumuluzee:
  logs:
    loggers:
      - name: com.kumuluz.ee.samples.kumuluzee_logs.CustomerResource
        level: TRACE
      - name: ''
        level: INFO

```

Here the root logger can be referenced by providing an empty string or a combination of whitespaces which will be trimmed to an empty string.

## Conclusion

In this article we briefly presented what KumuluzEE framework has to offer for development and common logging. Additional information about kumuluzee-logs and samples can be found here:
* [KumuluzEE Logs](https://github.com/kumuluz/kumuluzee-logs)
* [KumuluzEE simple logging sample](https://github.com/kumuluz/kumuluzee-samples/tree/master/kumuluzee-logs-simple)
* [Kumuluzee Logs sample](https://github.com/kumuluz/kumuluzee-samples/tree/master/kumuluzee-logs)