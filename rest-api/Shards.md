+ [/sh](#shard)
+ [/sh/{sh-id}](#sh-id)
+ [/sh/members](#sh-members)
+ [/sh/{sh-id}/members/{id}](#sh-members-id)
+ [/sh/{sh-id}/configservers](#sh-configservers)
+ [/sh/{sh-id}/routers](#sh-routers)

## <a id="shard" href="#shard">/sh</a>

[MongoDB Sharding Manual](http://docs.mongodb.org/manual/sharding/)

*Methods*:

+ **POST** - create and get up new Shard Cluster  

Shard Cluster Configuration contains:  
+ **id** - cluster name (optional)
+ **auth_key** - authentication key (optional)
+ **login** - username for the admin collection (optional)
+ **password** - password (optional)
+ **routers** - list of routers configurations (required, default: [{}])
+ **configsvrs** - list of config servers configurations (required, default: [{}])
+ **members** - cluster's shards (required)
  
*routers* configuration is a [host config](hosts#wiki-hosts) with name=mongos  
*configsvrs* configuration is a [host config](hosts#wiki-hosts) with name=mongod and configsvr=true  
*members* configuration contains:
+ **id** - shard name 
+ **shardParams** - [host config](hosts#wiki-hosts) if shard is a host , otherwise [replicaset config](replica-set#wiki-replica-set).   
*shardParams* can contains option 'tags' as a list of shard tags.


    Example:
```javascript
{"id":"shard_cluster_1", 
"auth_key": "secret", // [optional]  - authentication key
"login": "admin", // [optional] - username for the admin collection
"password":"adminpass",  // [optional] - password
"routers": [{"port":2323}, {}], // list of routers
"configsvrs": [{"port": 2315}, {}, {}], // list of config servers
"members": [  // list of members
    {"id": "sh01", "shardParams":{"tags": ["tag1", "tag2"]}}, // host
    {"id": "sh02", "shardParams": {"port":2320, "tags": ["otherTag"]}}, // host
    {"id": "sh-rs-01", "shardParams": {"id": "rs1", "tags": ["replTag"], "members": [{}, {}]}},  // replicaset
   {} // host with deafult options
]}

```

    *available response representations:*
     + 200 - Returned if create shard cluster was successful

        Example:  
```javascript
{"configsvrs": [{"hostname": "localhost:2315",
                  "id": "1429155e-0105-4726-8090-aa742a83a01f"},
                 {"hostname": "localhost:1025",
                  "id": "f0e9afa8-01c3-48b0-bb8c-27d5f8c31b58"},
                 {"hostname": "localhost:1026",
                  "id": "eee965a4-574e-4fe5-852a-7ed53e6e047c"}],
 "id": "shard_cluster_1",
 "members": [{"_id": "90cefef6-c091-4ae1-90f7-e03bb51a135a",
               "id": "dd2ed2bc-1a8d-49b6-a7cd-414c919a3586",
               "isHost": true,
               "tags": []},
              {"_id": "0d6901ea-1064-42ac-9311-0876d070bb9c",
               "id": "sh01",
               "isHost": true,
               "tags": ["tag1", "tag2"]},
              {"_id": "rs1",
               "id": "sh-rs-01",
               "isReplicaSet": true,
               "tags": ["replTag"]},
              {"_id": "34afd26e-3eef-4c55-ba63-7573cc7f3929",
               "id": "sh02",
               "isHost": true,
               "tags": ["otherTag"]}],
 "routers": [{"hostname": "localhost:2323",
               "id": "e36d9885-d71b-4c16-ac58-f3b1d82a3c19"},
              {"hostname": "localhost:1027",
               "id": "7ed0eee0-ce7f-4ea7-ad1f-224ecbf0f082"}]}

```
     + 500 - Returned if create shard cluster was fail 

## <a id="sh-id" href="#sh-id">/sh/{sh-id}</a>
*Parameters*:
+ **sh id** - string contains the shard cluster id

*Methods*:

+ **GET** -  info about configuration  

    *available response representations:*
     + 200 - application/json

    Example:
```javascript
{"configsvrs": [{"hostname": "localhost:2315",
                  "id": "1429155e-0105-4726-8090-aa742a83a01f"},
                 {"hostname": "localhost:1025",
                  "id": "f0e9afa8-01c3-48b0-bb8c-27d5f8c31b58"},
                 {"hostname": "localhost:1026",
                  "id": "eee965a4-574e-4fe5-852a-7ed53e6e047c"}],
 "id": "shard_cluster_1",
 "members": [{"_id": "90cefef6-c091-4ae1-90f7-e03bb51a135a",
               "id": "dd2ed2bc-1a8d-49b6-a7cd-414c919a3586",
               "isHost": true,
               "tags": []},
              {"_id": "0d6901ea-1064-42ac-9311-0876d070bb9c",
               "id": "sh01",
               "isHost": true,
               "tags": ["tag1", "tag2"]},
              {"_id": "rs1",
               "id": "sh-rs-01",
               "isReplicaSet": true,
               "tags": ["replTag"]},
              {"_id": "34afd26e-3eef-4c55-ba63-7573cc7f3929",
               "id": "sh02",
               "isHost": true,
               "tags": ["otherTag"]}],
 "routers": [{"hostname": "localhost:2323",
               "id": "e36d9885-d71b-4c16-ac58-f3b1d82a3c19"},
              {"hostname": "localhost:1027",
               "id": "7ed0eee0-ce7f-4ea7-ad1f-224ecbf0f082"}]}

```
     + 404 - Returned if the Shard Cluster doesn't exist  

+ **DELETE** - remove Shard Cluster
  
	*available response representations:*
 
	  + 204 - Returned if delete was successful 
	  + 400 - Returned if delete was fail 

## <a id="sh-members" href="#sh-members">/sh/{sh-id}/members</a>
*Parameters*:
+ **sh-id** - string contains the shard cluster id

*Methods*:

+ **POST** - add member to shard cluster

    Example:
```javascript
{ "id": "sh01" }  // is host
```
or
```javascript
{ "id": "sh-rs", "shardParams": {"id": "rs7", "members": [{}, {}]}}  // is replica set
```

    *available response representations:* 
    + 200 - Returned info about new member 

       Example:  
```javascript
{  "id": "sh03",  // shard name
   "_id": "179974a1-c42b-460c-84c4-7f352b4b154d",  // original host id
   "isHost": true}
```
or
```javascript
{  "id": "sh-rs",  // shard name
   "_id": "rs7",   // original replica set id
   "isReplicaSet": true
}
```
    + 500 - Returned if create shard cluster was fail 

+ **GET** - return list of Shard Cluster's members

	*available response representations:*

	  + 200 - application/json 

	    Example:
```javascript
[ { "id": "sh-rs-01",
     "_id": "rs1", 
     "isReplicaSet": true
  },
  { "id": "sh-rs",,
    "_id": "rs7",  
    "isReplicaSet": true
  },
  { "id": "c66c707d-6e74-4b0a-b4db-7ade1c92ff5f",
    "_id": "c0642fe6-85eb-4b7d-b721-300375e4518e",  
    "isHost": true
  },
  { "id": "sh01",
    "_id": "e6d3e7ae-abd2-4c4c-bb77-806b469f2619",  
    "isHost": true
  },
  { "id": "sh03",
    "_id": "179974a1-c42b-460c-84c4-7f352b4b154d",  
    "isHost": true
  },
  { "id": "sh02",
    "_id": "1420609d-d958-4180-b27e-6d8cc07bc883",  
    "isHost": true
  }
]
```
	  + 404 - Returned if the Shard Cluster doesn't exist  

## <a id="sh-members-id" href="#sh-members-id">/sh/{sh-id}/members/{member-id}</a>
*Parameters*:
+ **sh-id** - string contains the shard cluster id
+ **member-id** - string contains the member id

*Methods*:

+ **GET** - info about member  
    *available response representations:*
    + 200 - application/json
      Example:
```javascript
{ "id": "sh01",
  "_id": "e6d3e7ae-abd2-4c4c-bb77-806b469f2619",
  "isHost": True
}
```
    + 404 - Returned if the member doesn't exist


+ **DELETE** - remove member from shard cluster
  
	*available response representations:*
 
	  + 204 - application/json  
	    Example:
```javascript
{ "msg": "draining started successfully",  // shard still exists
  "ok": 1.0,
  "shard": "sh01",
  "state": "started"
}
```
or
```javascript
{ "msg": "removeshard completed successfully",  // shard has removed
  "ok": 1.0,
  "shard": "sh01",
  "state": "completed"
}
```
	  + 400 - Returned if delete was fail 


## <a id="sh-configservers" href="#sh-configservers">/sh/{sh-id}/members/configservers</a>
*Parameters*:
+ **sh-id** - string contains the shard cluster id

*Methods*:

+ **GET** - returl list of configservers
  
    *available response representations:*
    + 200 - application/json 
      Example:  
```javascript
[ { "hostname": "127.0.1.1:2315",
   "id": "a32183c6-d984-47ec-b3bb-7d7222ab825e"
  },
 { "hostname": "127.0.1.1:1025",
   "id": "0eb4fa94-eeef-44cb-9d35-672ca5b60d4d"
 },
 { "hostname": "127.0.1.1:1026",
   "id": "cbd6b114-fbe0-4cfd-8de2-b2b49b21c112"
 }
]
```
	*available response representations:*

	  + 200 - if the primary stepdown successfully
	  + 500 - if an error occurred when stepdown primary host

## <a id="sh-routers" href="#sh-routers">/sh/{sh-id}/members/routers</a>
*Parameters*:
+ **sh-id** - string contains the replica set id

*Methods*:

+ **GET** - return list of all arbiters for ReplicaSet  

    *available response representations:*
    + 200 - application/json 
     Example:  
```javascript
[ { "hostname": "127.0.1.1:2323",
    "id": "003bec3d-c717-4591-9a2b-192a37aa7ec1"
  },
 {  "hostname": "127.0.1.1:1027",
    "id": "2bc02907-88c7-4595-a4b1-d9355a5f76a6"
  }
]
```

+ **POST** - add new router to shard cluster

    Example:
```javascript
{ }
```

    *available response representations:* 
    + 200 - Returned info about new router 

       Example:  
```javascript
{ "hostname": u'127.0.1.1:1091',
   "id": "89b5c675-9cea-402b-a393-52dcd1353c75"
}
```
    + 500 - Returned if create shard cluster was fail 
