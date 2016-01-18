## Open Questions:
Lets say that an openid client gets a valid user authentication ID token from IDP service.
* Then What?
* How will this tie into overall security framework?
* How will we ensure that only openid authenticated users get access to protected resources?
* How will we ensure that openid authentication works with rest of the security framework (Spring Security)?

Actually a more fundamental question is, **_how will an openid application's authentication framework call into openid authentication client and get a valid user authentication ID?_** Once this is in place, then everything else becomes a normal security process, all about working with the security context of the HTTP session, just like as if principal had been authenticated with local username and password.

## Adding a custom authentication filter
It seems like, as per [Section 11.3 Filter Ordering](http://docs.spring.io/spring-security/site/docs/4.0.3.RELEASE/reference/htmlsingle/#filter-ordering) of the Spring security's web security architecture reference, we may have to add our own implementation of an "Authentication processing mechanism" - something akin to [`UsernamePasswordAuthenticationFilter`](http://docs.spring.io/spring-security/site/docs/4.0.1.RELEASE/apidocs/org/springframework/security/web/authentication/UsernamePasswordAuthenticationFilter.html). This new filter needs to extend [`AbstractAuthenticationProcessingFilter`](http://docs.spring.io/spring-security/site/docs/4.0.1.RELEASE/apidocs/org/springframework/security/web/authentication/AbstractAuthenticationProcessingFilter.html) so that this will be compatible with rest of the Spring security framework.

**Q: _How to register our own implementation of authentication filter with Spring Security?_**  
**A:** Spring security's `WebSecurityConfigurerAdapter.configure(HttpSecurity http)` can be used to insert our own filter using [`HttpSecurity.addFilter(Filter filter)`](https://docs.spring.io/spring-security/site/docs/3.2.2.RELEASE/apidocs/org/springframework/security/config/annotation/web/builders/HttpSecurity.html#addFilter(javax.servlet.Filter)) method.