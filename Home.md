**Cache** - use content of previous requests.

**Request's life cycle**: [?].

***

There are two ways to control content caching:
* Apply **OutputCache** attribute to action methods or controllers;
     1. Location;
     2. Varybyheader;
     3. VaryByParam;
* Configure caching programmatically.

Tools: fiddler. Reason: IE 304 <=> cache is retrieved from client (needs to be checked).

Notes:
* http-headers (no-cache, privte, public);
* client, server cache [vs? proxy, client and output ASP.NET cache];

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
