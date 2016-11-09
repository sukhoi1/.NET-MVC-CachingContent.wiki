There are two ways to control content caching:
* Apply an attribute to action methods or controllers;
* ?

Notes:
* http-headers (no-cache, privte, public);
* client cache;
* proxy cache;
* output ASP.NET cache;
* result code 304;

Note: event slightest variation in URL can cause the browser to bypass its cached data and make a request to server. For example "/Home/Index", "/Home", "/".

Table 1. OutputCache Attributes

Table 2. OutputCache Location.