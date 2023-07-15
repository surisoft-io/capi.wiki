# How CAPI is configured?

#### CAPI runs by default on port 8380
```yaml
server:
  port: 8380
```
#### CAPI needs Hazelcast for distributed cache. If runnng on Kubernetes, you will need to tell CAPI.
```yaml
capi:
  kubernetes: true
```
#### Zipkin integration is optional, so if you need, make sure to enable it.
```yaml
capi:
 zipkin:
   enabled: true
   endpoint: http://localhost:9411/api/v2/spans
```
#### CAPI can discover your API's/Routes using Consul, this is actually the fastest way to run CAPI without any persistence support. (in this example, CAPI will check for new/changes on Consul every 5 seconds)
```yaml
capi:
 consul:
  host: http://localhost:8500
    discovery:
      enabled: true
      timer:
        interval: 5
```
#### CAPI can have its own Certificate Trust Store and not use the JVM default. If you want, you need to enable it:
```yaml
capi:
  trust:
    store:
      enabled: true
      path: /your/cacerts/path
      password: changeit
```
#### By default, CAPI management endpoint is not protected, if you want to protect, you need to enable it:
```yaml
capi:
  manager:
    cors:
      host: http://localhost:4200 (the webapp allowed to consume the management services)
    security:
      enabled: true
      issuer: <your OIDC provider JWK endpoint>
```
### By default, no database is needed for CAPI, but if you want to manually register new API's/Route, you can enable and choose between H2, MySQL and Postgres. First enable persistence:
```yaml
  persistence:
    enabled: true
  db:
    discovery:
      timer:
        interval: 20
```
Then, configure your database
```yaml
  datasource:
    url: jdbc:mysql://localhost:3306/capi
    username: <your username>
    password: <your password>
```