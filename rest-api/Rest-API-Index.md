This page lists all the URIs and HTTP methods that may be used on them. In general, requests and response bodies are sent and received in JSON using the `application/json` mimetype unless otherwise documented. Mongo Orchestration uses Python's [json](https://docs.python.org/2/library/json.html) module, which is a strict JSON parser.

Mongo Orchestration provides a **versioned REST API**. To send a request to a particular version of a URI, place the version as the first component in that URI: `/<version>/rest/of/uri`. The current version is **v1**. Requests to a URI without the version will behave the same as sending a request to the latest version.

There is a `links` field in every non-empty response body sent from the server. The `links` field provides a list of related actions and resources to the action or resource requested, which take the following form:

```javascript
{
    "rel": "rel-name",          // Name of related action or resource
    "href": "/path/to/the/rel", // Path to the action or resource
    "method": "http-method",    // HTTP method to use to retrieve action or resource
    "template": {
        // template for request body
    }
}
```

In every list of links, there is one whose rel is `self` to identify the action or resource that was requested.

## API v1

`/v1` may be prepended to the following to send a request to this version of the API.

### Servers ###
+ [/servers](servers#wiki-servers) [POST, GET]
  - [/servers/{server-id}](servers#wiki-servers) [PUT, POST, GET, DELETE]

### Replica Sets ###
+ [/replica_sets](replica-sets#wiki-replica-set) [POST]
   + [/replica_sets/{repl-id}](replica-sets#wiki-rs-id) [POST, PUT, GET, DELETE]
       - [/replica_sets/{repl-id}/members](replica-sets#wiki-rs-members) [GET, POST, DELETE]
           + [/replica_sets/{repl-id}/members/{member-id}](replica-sets#wiki-rs-members-id) [GET, PUT, DELETE]
           + [/replica_sets/{repl-id}/primary](replica-sets#wiki-rs-primary) [GET, PUT, DELETE]
           + [/replica_sets/{repl-id}/secondaries](replica-sets#wiki-rs-secondaries) [GET, DELETE]
           + [/replica_sets/{repl-id}/arbiters](replica-sets#wiki-rs-arbiters) [GET, DELETE]
           + [/replica_sets/{repl-id}/hidden](replica-sets#wiki-rs-hidden) [GET, DELETE]

### Sharded Clusters ###
+ [/sharded_clusters](sharded-clusters#wiki-shard) [POST]
  - [/sharded_clusters/{cluster-id}](sharded-clusters#wiki-cluster-id) [POST, PUT, GET, DELETE]
    + [/sharded_clusters/{cluster-id}/shards](sharded-clusters#wiki-sh-members) [GET, POST]
      - [/sharded_clusters/{cluster-id}/shards/{shard-id}](sharded-clusters#wiki-sh-members-id) [GET, DELETE]
    + [/sharded_clusters/{cluster-id}/configsvrs](sharded-clusters#wiki-sh-configsvrs) [GET]
    + [/sharded_clusters/{cluster-id}/routers](sharded-clusters#wiki-sh-routers) [GET, POST]

### Releases ###
+ [/releases](releases#wiki-releases) [GET]
