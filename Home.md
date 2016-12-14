> Go to: https://github.com/sukhoi1/.NET-MVC/wiki/4.-Caching-Data-&-Content

**Cache** - use content of previous requests.

**Request's life cycle**:
* https://www.asp.net/mvc/overview/getting-started/lifecycle-of-an-aspnet-mvc-5-application
* https://www.asp.net/media/4773381/lifecycle-of-an-aspnet-mvc-5-application.pdf

***

There are two ways to control content caching:
* Apply **OutputCache** attribute to action methods or controllers;
     0. Duration;
     1. Location;
     2. VaryByHeader;
     3. VaryByParam;
     4. VaryByCustom;
     5. Caching Profiles, disable cache by updating config only (no changes to code);
     6. Reconfiguring cache for child actions (and when it won't work);
     7. Donut caching: https://github.com/moonpyk/mvcdonutcaching;
     8. Donut-hole caching;
     9. Configure caching from code;
     10. Validate cache;
* Configure caching programmatically.

Location:
* Server-side memory cache (is the synonym to output ASP.NET cache);
* Cache-Control, http-header values: private, public, no-cache (controls caching by clients and proxies);

***

### Tools:

~~Glimpse~~ - can only report on requests that server receives.

Fiddler - ensure the proper cookies, headers and cache directives are transferred between the client and server.

***

304 - not modified.

200 - OK.

***



**Note:** event slightest variation in URL can cause the browser to bypass its cached data and make a request to server. For example "/Home/Index", "/Home", "/".