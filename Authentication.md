# How CAPI protect Routes?

### How to enable?
```yaml
oidc:
  cookieName: X-CAPI-Authorization ```(optional)```
  provider:
    enabled: true
    host: http://localhost:8080
    realm: /realms/capi
    clientId: <client_id>
    clientSecret: <capi_secret>
```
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