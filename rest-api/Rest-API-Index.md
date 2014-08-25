This page lists all the URIs and HTTP methods that may be used on them. In general, requests and response bodies are sent and received in JSON using the `application/json` mimetype unless otherwise documented. Mongo Orchestration uses Python's [json](https://docs.python.org/2/library/json.html) module, which is a strict JSON parser.

### Hosts ###
+ [/hosts](hosts#wiki-hosts) [POST, GET]  
  - [/hosts/{host-id}](hosts#wiki-host) [PUT, POST, GET, DELETE] 

### ReplicaSet ###
+ [/rs](replica-set#wiki-replica-set) [POST]  
   + [/rs/{repl-id}](replica-set#wiki-rs-id) [PUT, GET, DELETE]
       - [/rs/{repl-id}/members](replica-set#wiki-rs-members) [GET, POST, DELETE]
           + [/rs/{repl-id}/members/{member-id}](replica-set#wiki-rs-members-id) [GET, PUT, DELETE]
              + [/rs/{repl-id}/members/{member-id}/start](replica-set#wiki-rs-members-id-start) [PUT]
              + [/rs/{repl-id}/members/{member-id}/stop](replica-set#wiki-rs-members-id-stop) [PUT]
              + [/rs/{repl-id}/members/{member-id}/restart](replica-set#wiki-rs-members-id-restart) [PUT]
              + [/rs/{repl-id}/members/{member-id}/freeze](replica-set#wiki-rs-members-id-freeze) [PUT]
           + [/rs/{repl-id}/primary](replica-set#wiki-rs-primary) [GET, PUT, DELETE]
           + [/rs/{repl-id}/primary/stepdown](replica-set#wiki-rs-primary-stepdown) [PUT]
           + [/rs/{repl-id}/secondaries](replica-set#wiki-rs-secondaries) [GET, DELETE]
           + [/rs/{repl-id}/arbiters](replica-set#wiki-rs-arbiters) [GET, DELETE]
           + [/rs/{repl-id}/hidden](replica-set#wiki-rs-hidden) [GET, DELETE]

### Shards ###
+ [/sh](shards#wiki-shard) [POST]  
  - [/sh/{sh-id}](shards#wiki-sh-id) [PUT, GET, DELETE]  
    + [/sh/{sh-id}/members](shards#wiki-sh-members) [GET, POST]  
      - [/sh/{sh-id}/members/{id}](shards#wiki-sh-members-id) [GET, DELETE]  
    + [/sh/{sh-id}/configservers](shards#wiki-sh-configservers) [GET]  
    + [/sh/{sh-id}/routers](shards#wiki-sh-routers) [GET, POST]  