# How to make your service discovered by Consul and CAPI?

CAPI integrates with Hashicorp Consul (see Configuration, to find how to enable).
The following example uses a dummy service implemented with Spring Boot.

There are many strategies of making your service to be discovered by Consul, but for simplicity we will just mention 2:
* Install Hashicorp Consul agent on your Kubernetes cluster: (https://developer.hashicorp.com/consul/docs/k8s)
* Enable Consul auto discovery on your Spring Boot project. 

### Let's use the second for our example

Make sure to include the following dependencies in your project:
```xml
<dependency>
  <groupId>org.springframework.cloud</groupId>
  <artifactId>spring-cloud-starter-consul</artifactId>
  <version>4.0.2</version>
</dependency>
<dependency>
  <groupId>org.springframework.cloud</groupId>
  <artifactId>spring-cloud-starter-consul-discovery</artifactId>
  <version>4.0.2</version>
</dependency>
```

Now that Consul is enabled, you will need to tell Consul about your service, using your application file:
```yaml
server
  port: 8080
spring:
  application:
    name: dummy
  cloud:
    consul:
      enabled: true
      port: 8500
      host: http://localhost
      discovery:
        instance-id: dummy-localhost-${server.port}
        instance-group: dev
        scheme: http
        hostname: localhost
        port: ${server.port}
        tags: Owner=Your name, emailid=mail@domain.com
        metadata:
          group: dev
        health-check-url: http://localhost:${server.port}/actuator/health
```
As soon your service is running, will self register on Consul, and it should now be visible by CAPI.

If CAPI is running with the default configuration on your localhost, you should now be able to call your service using CAPI, like this:
```
curl http://localhost:8380/capi/dummy/dev/actuator/health
```
If you then scale up your service by having another instance running on 8081, that instance will also self register on Consul and it will be added as a new node in the "dummy" service. CAPI will then detect this change and add the new node to the routing mechanism. 

After you will be able to observe CAPI load balancing between your 2 nodes.


