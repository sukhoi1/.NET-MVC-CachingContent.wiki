**Cache** - use content of previous requests.

**Request's life cycle**: [?].

***

There are two ways to control content caching:
* Apply **OutputCache** attribute to action methods or controllers;
     1. Location;
     2. VaryByHeader;
     3. VaryByParam;
* Configure caching programmatically.

Location:
* http-headers (no-cache, private, public);
* server-side memory cache (is the synonym to output ASP.NET cache);
* Cache-Control header values: private, public, no-cache => controls caching by clients and proxies;

***

### Tools:

~~Glimpse~~ - can only repost on requests that server receives.

Fiddler - 

***

304 - not modified.

200 - OK.

***



Note: event slightest variation in URL can cause the browser to bypass its cached data and make a request to server. For example "/Home/Index", "/Home", "/".

Table 1. OutputCache Attributes

Table 2. OutputCache Location.
