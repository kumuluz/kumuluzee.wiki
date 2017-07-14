# Configuration management with KumuluzEE 

This article presents motivation for using configuration management frameworks when developing microservices for 
cloud-native architectures, introduces configuration management in KumuluzEE and presents basic concepts 
and steps needed to enrich KumuluzEE applications with provided configuration managements concepts. 

## Configuration management for microservices 

Effective configuration management is important especially when designing microservices for cloud-native architectures. 
Ideally, developer is provided with options to inject configuration properties directly into application code, 
with values dynamically loaded from a pool of provided configuration sources, such as environment variables, 
property files, internal storage, etc. Main advantages of this design pattern are:

- separation of configuration properties and application code, 
- support for plugable configuration sources with unified interface,
- monitoring changes in configuration sources and dynamic reconfiguration without the need for redeploying 
applications.

## KumuluzEE

KumuluzEE microservices framework provides basic support for injecting configuration properties into microservices. 
It includes annotations for injecting configuration properties, which are dynamically loaded from basic configuration 
sources. Environment variables, YAML configuration files and java properties files are supported. Extensions for other 
external dedicated configuration sources such as etcd and Consul use the same interfaces and can be included as a 
KumuluzEE Config extension. 

Annotations, interfaces and implementation for basic configuration sources are part of *cdi* KumuluzEE module.

## Getting started

Basic concepts for managing configuration with KumuluzEE are configuration parameter keys, configuration sources, 
properties bean and annotations. When developing microservices with KumuluzEE we first have to structure our 
configuration properties keys, define configuration sources with configuration values, create a properties bean and 
extend it with appropriate configuration annotations. Each step is explained in more detail in following sections.

## Configuration parameter keys

Configuration parameters are stored in the key-value format (e.g. port=8080). For better transparency, configuration 
keys are organised into tree structure. Example configuration structure:

```
- environments
    - dev
        - name
        - base-url
    - test:
        - name
        - urls
        - port
        - maintenance
        ...
    - prod 
        ...
``` 

Configuration parameter key names reflect the tree structure of the configuration. In key names, individual layers of 
the tree structure are separated with dots. Example key from the configuration above is *environments.dev.name*. 
Key names are written in spinal-case format, e.g. *environments.dev.base-url*.

## Configuration sources

Configuration properties can be stored in different configuration sources. Value can be a string, an object or an 
array. Configuration is loaded from all available sources according to their priorities; if a key is not defined in a 
source with the highest priority, it is looked-up in the source with lower priority (and so on). All supported source 
formats are described further in this section. Sources are listed in order of priority, where the first source has the 
highest priority. 

### Environment variables

Configuration properties defined as environment variables have the highest priority and can be used to override other
configuration sources. Configuration keys have to be written in standard format for environment variables, i.e. with 
capital case letters and tree levels separated with underscores. Hyphens in key names can be omitted. Configuration framework will first look for a key without hyphens, e.g.: 

```
ENVIRONMENTS_DEV_BASEURL=host1.services.local
```

If a key in this format does not exist, it will then try to look for a key with hyphens, e.g.:

```
ENVIRONMENTS_DEV_BASE-URL=host1.services.local
``` 

### YAML

Configuration in YAML format is loaded from file *config.yml* or *config.yaml* stored in resources folder. File 
structure mirrors the tree structure of configuration keys. Example file: 

```yaml
environments:
    dev:
        name: Development environment
        base-url: localhost
    test:
        name: Test environment
        urls:
            - host1.services.local
            - host2.services.local
        port: 8080
        maintenance: false
``` 

### Java properties

If YAML file is not present, configuration is loaded from *config.properties* file stored in resources folder. Example 
file:

```
environments.dev.name=Development environment
environments.dev.base-url=localhost
environments.test.name=Test environment
environments.test.urls[0]=host1.services.local
environments.test.urls[1]=host2.services.local
environments.test.port=8080
environments.test.maintenance=false
```

Configuration properties defined in Java properties file have the lowest priority.

## Properties bean

After we defined our configuration properties, we have to define a CDI bean that will hold our configuration 
properties during application lifecycle. Configuration can be injected into any application scoped bean. A pattern 
with one dedicated properties bean for storing and accessing configuration is encouraged. Configuration properties 
can be stored in fields of types String, Boolean, Integer, Float and Double. All fields shall have publicly available 
getter and setter methods. 

An example properties bean that can be used to access configuration properties:      
       
```java
@ApplicationScoped
public class ConfigPropertiesExample {
    
    private String baseUri;
    private String port;
    private Boolean maintenance;
    
    // getter and setter methods
}
```

## Annotations 

To enable automatic configuration injection, we have to annotate our properties bean with `@ConfigBundle` annotation. 

Annotation `@ConfigBundle` takes one parameter that represents the first part of the key, typically a prefix that is 
the same for all keys defined in the bean. If value is not provided, it is set to bean name in spinal-case format (e.g. 
*config-properties-example*).

Second part of the key is taken from the field name. Field *port* in example bellow maps to key *environments.test.port*. 
This behavior can be overwritten with annotation `@ConfigValue` by specifying second part of the key with parameter 
*value*, which overrides field name used to form a configuration key (e.g. *environments.test.urls[1]*). 

At bean initialisation, all fields with publicly available setters will be initialised from configuration sources 
according to specified key names.   

An example properties bean that with configuration annotations:      
       
```java
@ApplicationScoped
@ConfigBundle("environments.test")
public class ConfigPropertiesExample {
    
    @ConfigValue("urls[1]")
    private String baseUri;
    private String port;
    private Boolean maintenance;
    
    // getter and setter methods
}
```

This bean can then be injected and used anywhere in application to access injected configuration properties. Example: 

```java
@Inject
private ConfigPropertiesExample configProperties;

String url = configProperties.getBaseUrl();
```

## Conclusion

In this article we presented an importance of configuration management and showed basic steps for implementing 
efficient configuration management with KumuluzEE framework. Additional configuration sources such as etcd and Consul
with corresponding documentation and tutorials can be found in extension KumuluzEE Config.  