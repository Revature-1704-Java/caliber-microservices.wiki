# Security in Monolithic Architecture
Security is set up using spring security, where every service has access to the Spring Security Context and can validate against it. Notable uses of the Spring Security Context in other parts of the monolith are the @PreAuthorize annotations used in controllers and their methods. isAuthenticated() is a Spring Security method that checks against the context to see if the current user has been assigned an authentication token by the Spring Security Context. The hasAnyRole() method checks against the roles, to see if the current request has been assigned a role in the Spring Security Context.

Unauthenticated requests are redirected to SalesForce Auth, then on a successful authentication, to the index page of Caliber. Authenticated requests are not intercepted, and go directly to the endpoint that they attempt to reach.

# Security in Microservice Architecture
Security has now been relegated to its own service, where the implementation of security was taken and slightly modified. The creation of cookies and role assignment work as before.
The redirecting of authenticated and unauthenticated requests has been placed in the Edge service (Zuul, Gatway). Unauthenticated requests still redirect to security, then to SalesForce, etc. They follow the same flow as before. Authenticated requests go directly to the service which they are trying to reach. 

## Considerations
Current implementation relies on the presence of cookies set by Caliber to be valid. Spring Cloud Security would be the next step, to integrate downstream SSO and pass on auth tokens with requests, to reinforce the security of the application and to more faithfully recreate the exact interactions present in the Monolithic Architecture.

# DTO in Monolithic Architecture
DTO now has its own controller to host the /dto/assessment/create, /dto/grade/create, and /dto/grade/update endpoints. The dto controllers permit all access to them from any authenticated request. The initial request will still redirect to SalesForce authentication. However, unlike most other requests, will then redirect to the appropriate endpoint they initially requested. 