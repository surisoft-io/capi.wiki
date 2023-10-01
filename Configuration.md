# How CAPI is configured?

#### CAPI runs by default on port 8380
```yaml
server:
  port: 8380
```
#### Traces integration is optional, so if you need, make sure to enable it. (Tested with Zipkin and Open Telemetry Collector).
```yaml
capi:
 traces:
   enabled: true
   endpoint: http://localhost:9411/api/v2/spans
```
#### CAPI can discover your Services's/Routes using Consul. (in this example, CAPI will check for new/changes on Consul every 5 seconds)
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
#### CAPI ignores OPTIONS calls by default. If you want CAPI to manage CORS, please enable it:
```yaml
capi:
  gateway:
    cors:
      management:
        enabled: true
```
