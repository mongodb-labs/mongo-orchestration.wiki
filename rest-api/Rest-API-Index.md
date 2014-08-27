This page lists all the URIs and HTTP methods that may be used on them. In general, requests and response bodies are sent and received in JSON using the `application/json` mimetype unless otherwise documented. Mongo Orchestration uses Python's [json](https://docs.python.org/2/library/json.html) module, which is a strict JSON parser.

### Hosts ###
+ [/servers](servers#wiki-hosts) [POST, GET]
  - [/servers/{server-id}](servers#wiki-host) [PUT, POST, GET, DELETE]

### ReplicaSet ###
+ [/replica_sets](replica-set#wiki-replica-set) [POST]
   + [/replica_sets/{repl-id}](replica-set#wiki-rs-id) [PUT, GET, DELETE]
       - [/replica_sets/{repl-id}/members](replica-set#wiki-rs-members) [GET, POST, DELETE]
           + [/replica_sets/{repl-id}/members/{member-id}](replica-set#wiki-rs-members-id) [GET, PUT, DELETE]
           + [/replica_sets/{repl-id}/primary](replica-set#wiki-rs-primary) [GET, PUT, DELETE]
           + [/replica_sets/{repl-id}/secondaries](replica-set#wiki-rs-secondaries) [GET, DELETE]
           + [/replica_sets/{repl-id}/arbiters](replica-set#wiki-rs-arbiters) [GET, DELETE]
           + [/replica_sets/{repl-id}/hidden](replica-set#wiki-rs-hidden) [GET, DELETE]

### Shards ###
+ [/sharded_clusters](shards#wiki-shard) [POST]
  - [/sharded_clusters/{sh-id}](shards#wiki-sh-id) [PUT, GET, DELETE]
    + [/sharded_clusters/{sh-id}/members](shards#wiki-sh-members) [GET, POST]
      - [/sharded_clusters/{sh-id}/members/{id}](shards#wiki-sh-members-id) [GET, DELETE]
    + [/sharded_clusters/{sh-id}/configservers](shards#wiki-sh-configservers) [GET]
    + [/sharded_clusters/{sh-id}/routers](shards#wiki-sh-routers) [GET, POST]