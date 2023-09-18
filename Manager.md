### Manager API
CAPI Manager is available on http://localhost:8380/swagger-ui.html
Security to this API is disabled by default, if you need to enable security you need to provide the following properties:
```yaml
capi:
  manager:
    security:
      enabled: true
      issuer: https://localhost:8443/auth/realms/master/protocol/openid-connect/certs
```
If security (oauth2) is enabled, CAPI needs the endpoint of your identity provider Public keys.
###### Read only run time info
* Get info about the running CAPI instance: `/manager/info`
* Get all cached (running) API's `/manager/cached`
* Get statistics about the routes. `/manager/stats/routes`

###### Manage your trust store
Certificate management is disabled by default, to enable it you need to provide a valid path to a truststore. 
CAPI will not change JVM default certificate.
To enable start CAPI with the following attributes:
```yaml
capi:
  trust:
    store:
      enabled: true
      path: /your/path/cacerts 
      password: changeit
```
With the Certificate Management enabled you can:
* Get all the certificates in the trust store
* Add a certificate to the trust store providing the certificate
* Remove a certificate from the trust store.

###### Manage your Clients (Authorization) Only available if your oauth2 provider is Keycloak
Client management is disabled by default, to enable it you need to enable `oidc.provider.enabled`.
See `Authorization`
With the Client Management enabled you can:
* Get all the clients (Client on Keycloak) managed by CAPI (all clients managed by CAPI, are prefixed with `capi_` in the name)
* Add a new Client (this operation will return a consumer `key` and `secret`)
* Subscribe a Client to an API. (CAPI will create a `role` on Keycloak and associate it to your client).
* Add a client to a group (CAPI will add an existing group to your client). (See `Configure Keycloak to support subscriptions)
