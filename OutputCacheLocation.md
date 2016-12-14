> Go to: https://github.com/sukhoi1/.NET-MVC/wiki/4.-Caching-Data-&-Content

Http-header values:

| Chache-Control  | Client cache | Proxy server cache |
| ------------- | ------------- | ------------- |
| public | +  | +  |
| private  | +  | - |
| no-cache  | -  | - |

Location values:

| Location  | Server | Http-header |
| ------------- | ------------- | ------------- |
| Any | + | public |
| ServerAndClient | + | private |
| Server | + | no-cache |
| Downstream  | - | public |
| Client | - | private |
| None | - | no-cache |