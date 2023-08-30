# How CAPI protect Routes?

### How to enable?
```yaml
oidc:
  cookieName: X-CAPI-Authorization (optional)
  provider:
    enabled: true
    host: http://localhost:8080
    realm: /realms/capi
    clientId: <client_id>
    clientSecret: <capi_secret>
```
### CAPI supports 2 ways of authorizing a Client (Consumer Key).
* Using a role for the Service being called. (i.e. to call /capi/customers/prod/ you need the role customers:prod)
It is important to understand that if you Client needs to call many Services (one role per service), your token maybe bigger than the max size supported by any server in the network. (i.e. http://nginx.org/en/docs/http/ngx_http_core_module.html#large_client_header_buffers)
* To prevent a token from growing you can instead add a group, and deploy a service with the group declared. 

### CAPI integrates with Keycloak and exposes 2 endpoints in the manager console to create Clients and Roles
* Creates a Client directly on Keycloak
* Subscribes to an API (by create a dedicated role with the API ID and adding the role to the created client)

## If enabled, CAPI protects the routes using a processor.
```java
if(authorizationHeader != null) {
    try {
        JWTClaimsSet jwtClaimsSet = httpUtils.authorizeRequest(authorizationHeader);
        if(!isApiSubscribed(jwtClaimsSet, contextToRole(contextPath))) {
            sendException(exchange, "Not subscribed");
        }
    } catch (AuthorizationException | BadJOSEException | ParseException | JOSEException | IOException e) {
        log.error(e.getMessage());
        sendException(exchange, e.getMessage());
    }
} else {
    sendException(exchange, "No authorization header provided");
}
```
#### For a JWT to be valid it needs to:
* Be valid (not expired)
* Be signed by the Keycloak realm configured.

#### If the token is valid, CAPI will check for the roles
```java
Map<String, Object> claimSetMap = jwtClaimsSet.getJSONObjectClaim(OIDCConstants.REALMS_CLAIM);
if(claimSetMap != null && claimSetMap.containsKey(OIDCConstants.ROLES_CLAIM)) {
    List<String> roleList = (List<String>) claimSetMap.get(OIDCConstants.ROLES_CLAIM);
    for(String claimRole : roleList) {
        if(claimRole.equals(role)) {
            return true;
        }
    }
}
```