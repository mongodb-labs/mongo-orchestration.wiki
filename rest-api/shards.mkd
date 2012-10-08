### Shards ###
Create Shard Cluster  

URI: `/sd`

*Methods*:  
**POST** - create and get up new ReplicaSet  
*Request Parameters*:

+ **shards** [required]   - list of [replica sets](replica-set)
+ **configsvr** *[optional]* - number of config servers
+ **routers** *[optional]*   - number of routers (mongos)
+ **timeout** *[optional]*      - (*default*: 1500), specify how long, in seconds, a command can take before server times out.

*available response representations:*

  + 200 - Returned if create shard cluster was successful  

Example:

    {
      "shards": [
          {
            "name": "repl-1",
            "secondary": 3,
            "nonVoting": 1,
            "hidden": 2,
            "secondaryOnly": 1,
            "timeout": 600
          },
          {
            "name": "repl-2",
            "secondary": 2,
            "secondaryOnly": 1,
            "timeout": 600
          },
          {
            "name": "repl-3",
            "secondary": 5,
            "secondaryOnly": 1,
            "timeout": 600
          }
        ],
      "configsvr": 3,
      "mongos": 3,
      "timeout": 1500
    }

  + 500 - Returned if create shard cluster set was fail  

URI: `/sd/{id}`

*Methods*:  
**GET** - return info about Shard object

*available response representations:*

  + 200 - application/json 

Example:  

    {
      "shards": [
          {
            "name": "repl-1",
            "secondary": 3,
            "nonVoting": 1,
            "hidden": 2,
            "secondaryOnly": 1,
            "timeout": 600
          },
          {
            "name": "repl-2",
            "secondary": 2,
            "secondaryOnly": 1,
            "timeout": 600
          },
          {
            "name": "repl-3",
            "secondary": 5,
            "secondaryOnly": 1,
            "timeout": 600
          }
        ],
      "configsvr": 3,
      "mongos": 3,
    }

  + 404 - Returned if the Shard not exist  

**DELETE** - remove Shard Cluster

*available response representations:*

  + 204 - Returned if delete was successful 
  + 400 - Returned if delete was fail 


#### Shard ReplicaSet ####
URI: `/sd/{id}/rs`  
see [ReplicaSet](replicaset) Collection

URI: `/sd/{id}/rs/{id}`  
see [ReplicaSet Object](replicaset)  


#### Shard Config Servers ####
URI: `/sd/{id}/configsvrs`

*Methods*:  
**GET** - return list of Config Servers

*available response representations:*  
  + 200 - application/json 

Example:  

    {
      {"id": "cf226ed5-9a17-4469-9588-472062ec7c87", "uri": "rs345:2212"},
      {"id": "ad19921c-6ab9-44f7-9be9-19fd5e89561d", "uri": "rs5:2212"}
    }

  + 404 - Returned if the Shard Cluster not exist  

URI: `/sd/{id}/configsvrs/{id}`  
see [Host Object](host)  

URI: `/sd/{id}/configsvrs/random`  
see [Host Object](host)  


#### Shard Mongos Instances ####
URI: `/sd/{id}/mongos`

*Methods*:  
**GET** - return list of all mongos instances  
**DELETE** - remove all mongos instances   
see [Host Object](host)  

URI: `/sd/{id}/mongos/{id}`  
*Methods*:  
**GET** - return info about mongos host  
**DELETE** - remove mongos instance   
see [Host Object](host)  


`/sd/{id}/mongos/{id}/start`  
`/sd/{id}/mongos/{id}/stop`  
`/sd/{id}/mongos/{id}/restart`  
see [Host Object](host)  

#### Shard Hosts ####
URI: `/sd/{id}/hosts`
 
*Methods*:  
**GET** - return list of Cluster hosts

*available response representations:*

  + 200 - application/json 

Example:  

    {
      {"id": "cf226ed5-9a17-4469-9588-472062ec7c87", "uri": "rs345:2212"},
      {"id": "ad19921c-6ab9-44f7-9be9-19fd5e89561d", "uri": "rs5:2212"}
    }

  + 404 - Returned if the Cluster not exist  

URI: `/sd/{id}/hs`  
see [Host](hosts) Collection

URI: `/sd/{id}/hs/{id}`  
see [Host Object](host)  
