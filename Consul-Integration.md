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

