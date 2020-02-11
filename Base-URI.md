+ [/ (base URI)](#base-uri)

<span id="base-uri"/>
<h2> <a id="base-uri" href="#base-uri">/ (base URI)</a></h2>
Result JSON object includes version for mongo-orchestration
and can be used for verifying service availability.

*Methods*:

+ **GET**     - mongo-orchestration version

  *available response representations:*
  + 200 - application/json  

  Example:  
```javascript
{
    "links": [
        {
            "href": "/v1/releases",
            "method": "GET",
            "rel": "get-releases"
        },
        {
            "href": "/v1",
            "method": "GET",
            "rel": "self"
        },
        {
            "href": "/v1/servers",
            "method": "GET",
            "rel": "get-servers"
        },
        {
            "href": "/v1/servers",
            "method": "POST",
            "rel": "add-server"
        },
        {
            "href": "/v1/replica_sets",
            "method": "POST",
            "rel": "add-replica-set"
        },
        {
            "href": "/v1/replica_sets",
            "method": "GET",
            "rel": "get-replica-sets"
        },
        {
            "href": "/v1/sharded_clusters",
            "method": "POST",
            "rel": "add-sharded-cluster"
        },
        {
            "href": "/v1/sharded_clusters",
            "method": "GET",
            "rel": "get-sharded-clusters"
        }
    ],
    "service": "mongo-orchestration",
    "version": "0.9"
}
```
