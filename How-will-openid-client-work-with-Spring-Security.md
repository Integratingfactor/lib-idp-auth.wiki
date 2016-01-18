## Open Questions:
Lets say that an openid client gets a valid user authentication ID token from IDP service.
* Then What?
* How will this tie into overall security framework?
* How will we ensure that only openid authenticated users get access to protected resources?
* How will we ensure that openid authentication works with rest of the security framework (Spring Security)?

Actually a more fundamental question is, **_how will an openid application's authentication framework call into openid authentication client and get a valid user authentication ID?_** Once this is in place, then everything else becomes a normal security process, all about working with the security context of the HTTP session, just like as if principal had been authenticated with local username and password.