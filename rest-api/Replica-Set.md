+ [/rs](#replica-set) POST
+ [/rs/{repl-id}](#rs-id) PUT GET DELETE
+ [/rs/{repl-id}/members](#rs-members) POST GET
+ [/rs/{repl-id}/members/{member-id}](#rs-members-id) GET PUT DELETE
+ [/rs/{repl-id}/members/{member-id}/start](#rs-members-id-start) PUT
+ [/rs/{repl-id}/members/{member-id}/stop](#rs-members-id-stop) PUT
+ [/rs/{repl-id}/members/{member-id}/restart](#rs-members-id-restart) PUT
+ [/rs/{repl-id}/members/{member-id}/freeze](#rs-members-id-freeze) PUT
+ [/rs/{repl-id}/primary](#rs-primary) GET
+ [/rs/{repl-id}/primary/stepdown](#rs-primary-stepdown) PUT
+ [/rs/{repl-id}/secondaries](#rs-secondaries) GET
+ [/rs/{repl-id}/arbiters](#rs-arbiters) GET
+ [/rs/{repl-id}/hidden](#rs-hidden) GET

## <a name="replica-set" href="#replica-set">/rs</a>

[ReplicaSet](http://www.mongodb.org/display/DOCS/Replica+Sets) collection

*Methods*:

+ **POST** - create and get up new ReplicaSet

    Example:
```javascript
{
  "preset": "basic.json", // [optional] - configuration file on server, e.g., configurations/rs/basic.json
  "id": "default",  // [optional] replica set name
  "auth_key": "secret phrase",   // [optional]  - authentication key
  "login": "admin", // [optional] - username for the admin collection
  "password": "adminpass", // [optional] - password
  "timeout": 300,  // [optional] - (default: 300), specify how long, in seconds, a command can take before server times out.
  "sslParams": { "sslCAFile" : "~/ca.pem" }, // [optional] - SSL options http://docs.mongodb.org/manual/administration/ssl/
  "members": // list of member config   
     [ {"rsParams": {"hidden":true, "priority":0}, "procParams": {"port":3333, "smallfiles": true}}, 
       {"rsParams":{"arbiterOnly":true}, "procParams": {"port": 3334}}, 
       {"sslParams": { "sslCAFile" : "~/ca.pem" }}, // use default parameters with SSL
       {}  // use default parameters
     ]
}
```
If `preset` is specified, parameters are first loaded from the server-side configuration file,
e.g., `configurations/rs/basic.json`,
and then updated with any other supplied parameters.
The update is a deep merge so that individual leaf values can be overridden by supplied parameters.

Minimal example:  
```javascript
{
  "preset": "basic.json", // [optional] - configuration file on server, e.g., configurations/rs/basic.json
}
```
In this minimal example, all parameters are supplied from the server-side configuration file.
If `id` is not specified in the configuration file, a uuid is generated for the `id`.

**mongo-orchestration** uses specific values for members parameters for best performance: 
```javascript
{"noprealloc": true, "nojournal": true, "smallfiles": true, "oplogSize": 10}
```

Each of members has **two** type of parameters:  
+ *rsParams* - [replicaset specific parameters](http://docs.mongodb.org/manual/reference/replica-configuration/)
+ *procParams* - [instance's specific parameters](http://docs.mongodb.org/manual/reference/configuration-options/)  

    *available response representations:*
     + 200 - Returned if create replica set was successful

        Example:  
```javascript
{
 "auth_key": "secret phrase",
 "id": "default",
 "members": [{"_id": 0,
               "host": "localhost:3333",
               "host_id": "0438e87a-3487-47a1-96f7-b95f533b6387"},
              {"_id": 1,
               "host": "localhost:3334",
               "host_id": "aa1acb8c-bc8e-4490-acea-945be43cab04"},
              {"_id": 2,
               "host": "localhost:1025",
               "host_id": "bc0bd1fd-826e-401e-8033-f3203e922621"},
              {"_id": 3,
               "host": "localhost:1026",
               "host_id": "c933572d-4824-42a7-a0d9-3386335a945a"}
           ],
 "orchestration": "rs",
 "uri": "localhost:3333,localhost:3334,localhost:1025,localhost:1026/?replicaSet=default",
 "mongodb_uri": "mongodb://localhost:3333,localhost:3334,localhost:1025,localhost:1026/?replicaSet=default"}
```
     + 500 - Returned if create replica set was fail 

## <a name="rs-id" href="#rs-id">/rs/{repl-id}</a>
*Parameters*:
+ **repl id** - string contains the replica set id

*Methods*:
+ **PUT** -  Create a new Replica Set with the given `repl-id`.

This functions in much the same way as a `POST` request to [`/rs`](#replica-set), except that the `id` is given as part of the URI rather than the request body. The response from the server is identical to that of a `POST` to `/rs`.

+ **GET** -  info about ReplicaSet object  

    *available response representations:*
     + 200 - application/json

    Example:
```javascript
{
 "auth_key": "secret phrase",
 "id": "default",
 "members": [{"_id": 0,
               "host": "localhost:3333",
               "host_id": "0438e87a-3487-47a1-96f7-b95f533b6387"},
              {"_id": 1,
               "host": "localhost:3334",
               "host_id": "aa1acb8c-bc8e-4490-acea-945be43cab04"},
              {"_id": 2,
               "host": "localhost:1025",
               "host_id": "bc0bd1fd-826e-401e-8033-f3203e922621"},
              {"_id": 3,
               "host": "localhost:1026",
               "host_id": "c933572d-4824-42a7-a0d9-3386335a945a"}
           ]
}
```
    + 404 - Returned if the ReplicaSet does not exist  

+ **DELETE** - remove ReplicaSet
  
	*available response representations:*
 
	  + 204 - Returned if delete was successful 
	  + 400 - Returned if delete was fail 

## <a name="rs-members" href="#rs-members">/rs/{repl-id}/members</a>
*Parameters*:
+ **repl-id** - string contains the replica set id

*Methods*:

+ **POST** - add new node to replica set

    Example:
```javascript
{ "rsParams": { "hidden": true, "priority":0 }, "procParams": {"port": 4444} }
```
    *available response representations:* 
    + 200 - Returned list of all members 

       Example:  
```javascript
{"_id": 4,
 "host_id": "657b7fce-c8bf-4d61-96a3-0d4325e8ee5d",
 "procInfo": {"alive": True,
               "name": "/usr/bin/mongod",
               "optfile": "/tmp/mongo-GNl2Qp",
               "params": {"auth": True,
                           "dbpath": "/tmp/mongo-Doob71",
                           "keyFile": "/tmp/mongo-Doob71/key",
                           "nojournal": True,
                           "noprealloc": True,
                           "oplogSize": 10,
                           "port": 4444,
                           "replSet": "default",
                           "smallfiles": True},
               "pid": 935},
 "rsInfo": {"hidden": True, "primary": False, "secondary": True},
 "statuses": {"locked": False, "mongos": False, "primary": False},
 "uri": "localhost:4444",
 "mongodb_uri": "mongodb://localhost:4444"}
```
    + 500 - Returned if create replica set was fail 

+ **GET** - return list of ReplicaSets members

	*available response representations:*

	  + 200 - application/json 

	    Example:
```javascript
[{"_id": 0,
  "host": "localhost:3333",
  "host_id": "0438e87a-3487-47a1-96f7-b95f533b6387"},
 {"_id": 1,
  "host": "localhost:3334",
  "host_id": "aa1acb8c-bc8e-4490-acea-945be43cab04"},
 {"_id": 2,
  "host": "localhost:1025",
  "host_id": "bc0bd1fd-826e-401e-8033-f3203e922621"},
 {"_id": 3,
  "host": "localhost:1026",
  "host_id": "c933572d-4824-42a7-a0d9-3386335a945a"},
 {"_id": 4,
  "host": "localhost:4444",
  "host_id": "657b7fce-c8bf-4d61-96a3-0d4325e8ee5d"}]
```
	  + 404 - Returned if the ReplicaSet not exist  

## <a name="rs-members-id" href="#rs-members-id">/rs/{repl-id}/members/{member-id}</a>
*Parameters*:
+ **repl-id** - string contains the replica set id
+ **member-id** - string contains the member id

*Methods*:

+ **GET** - info about member
    *available response representations:*
    + 200 - application/json
      Example:
```javascript
{"_id": 0,
 "host_id": "0438e87a-3487-47a1-96f7-b95f533b6387",
 "procInfo": {"alive": True,
               "name": "/usr/bin/mongod",
               "optfile": "/tmp/mongo-uG9WXg",
               "params": {"auth": True,
                           "dbpath": "/tmp/mongo-3OsuAx",
                           "keyFile": "/tmp/mongo-3OsuAx/key",
                           "nojournal": True,
                           "noprealloc": True,
                           "oplogSize": 10,
                           "port": 3333,
                           "replSet": "default",
                           "smallfiles": True},
               "pid": 32607},
 "rsInfo": {"hidden": True, "primary": False, "secondary": True},
 "statuses": {"locked": False, "mongos": False, "primary": False},
 "uri": "localhost:3333",
 "mongodb_uri": "mongodb://localhost:3333"}
```
    + 404 - Returned if the member not exist

+ **PUT** - change member params

    Example:
```javascript
{"rsParams": {"hidden": false, "priority": 5}}
```
    *available response representations:*
    + 200 - application/json
      Example
```javascript
{"_id": 0,
 "host_id": "74c74524-b66b-4f04-bbbc-14d78f86961c",
 "procInfo": {"alive": True,
               "name": "/usr/bin/mongod",
               "optfile": "/tmp/mongo-JV_MLO",
               "params": {"auth": True,
                           "dbpath": "/tmp/mongo-Yn2i5o",
                           "keyFile": "/tmp/mongo-Yn2i5o/key",
                           "nojournal": True,
                           "noprealloc": True,
                           "oplogSize": 10,
                           "port": 3333,
                           "replSet": "default",
                           "smallfiles": True},
               "pid": 2521},
 "rsInfo": {"primary": True, "secondary": False},
 "statuses": {"locked": False, "mongos": False, "primary": True},
 "uri": "localhost:3333",
 "mongodb_uri": "mongodb://localhost:3333"}
```
    + 500 - Returned if fail  

+ **DELETE** - remove member from replica set (stopped instances and erase all data)
  
	*available response representations:*
 
	  + 204 - Returned if delete was successful 
	  + 400 - Returned if delete was fail 


## <a name="rs-members-id-start" href="#rs-members-id-start">/rs/{repl-id}/members/{member-id}/start</a>
*Parameters*:
+ **repl-id** - string contains the replica set id
+ **member-id** - string contains the member id

*Methods*:

+ **PUT** - get up sleeping member
    Example:
```javascript
{
  "timeout": 120  // [optional] - (default: 300), specify how long, in seconds, a command can take before server times out.
} 
```
	*available response representations:*

	  + 200 - if the host started successfully
	  + 500 - if an error occurred while start host  

## <a name="rs-members-id-stop" href="#rs-members-id-stop">/rs/{repl-id}/members/{member-id}/stop</a>
*Parameters*:
+ **repl-id** - string contains the replica set id
+ **member-id** - string contains the member id

*Methods*:

+ **PUT** - stop member process

    Example:
```javascript
{
  "timeout": 120  // [optional] - (default: 300), specify how long, in seconds, a command can take before server times out.
} 
```
	*available response representations:*

	  + 200 - if the member stopped successfully
	  + 500 - if an error occurred while stop member  


## <a name="rs-members-id-restart" href="#rs-members-id-restart">/rs/{repl-id}/members/{member-id}/restart</a>
*Parameters*:
+ **repl-id** - string contains the replica set id
+ **member-id** - string contains the member id

*Methods*:

+ **PUT** - restart member
    Example:
```javascript
{
  "timeout": 120  // [optional] - (default: 300), specify how long, in seconds, a command can take before server times out.
} 
```

	*available response representations:*

	  + 200 - if the memver restarted successfully
	  + 500 - if an error occurred while restart member  

## <a name="rs-members-id-freeze" href="#rs-members-id-freeze">/rs/{repl-id}/members/{member-id}/freeze</a>
*Parameters*:
+ **repl-id** - string contains the replica set id
+ **member-id** - string contains the member id

*Methods*:

+ **PUT** - freeze member
    Example:
```javascript
{
  "timeout": 120  // [optional] - (default: 60), specify the duration in seconds of this operation.
} 
```

	*available response representations:*

	  + 200 - if the member freezed successfully
	  + 500 - if an error occurred while freeze member  

## <a name="rs-primary" href="#rs-primary">/rs/{repl-id}/primary</a>
*Parameters*:
+ **repl-id** - string contains the replica set id

*Methods*:

+ **GET** - return info about primary member

    Example:  
```javascript
{"_id": 2,
 "host_id": "7be3c58c-823e-447d-b2f7-e197a96255b2",
 "procInfo": {"alive": True,
               "name": "/usr/bin/mongod",
               "optfile": "/tmp/mongo-4DfJHa",
               "params": {"auth": True,
                           "dbpath": "/tmp/mongo-Ysc3IY",
                           "keyFile": "/tmp/mongo-Ysc3IY/key",
                           "nojournal": True,
                           "noprealloc": True,
                           "oplogSize": 10,
                           "port": 1025,
                           "replSet": "default",
                           "smallfiles": True},
               "pid": 2613},
 "rsInfo": {"primary": True, "secondary": False},
 "statuses": {"locked": False, "mongos": False, "primary": True},
 "uri": "localhost:1025",
 "mongodb_uri": "mongodb://localhost:1025"}

```
## <a name="rs-primary-stepdown" href="#rs-primary-stepdown">/rs/{repl-id}/primary/stepdown</a>
*Parameters*:
+ **repl-id** - string contains the replica set id

*Methods*:

+ **PUT** - forces the primary of the replica set to relinquish its status as primary

	*acceptable request representations:*  application/json  

	 Example:
```javascript
{
  "timeout": 120  // [optional] - (default: 60), number of seconds to avoid election to primary.
} 
```

	*available response representations:*

	  + 200 - if the primary stepdown successfully
	  + 500 - if an error occurred when stepdown primary host  

## <a name="rs-secondaries" href="#rs-secondaries">/rs/{repl-id}/secondaries</a>
*Parameters*:
+ **repl-id** - string contains the replica set id

*Methods*:

+ **GET** - return list of secondaries hosts
  
    *available response representations:*
    + 200 - application/json 
      Example:  
```javascript
[{"_id": 3,
  "host": "localhost:1026",
  "host_id": "0606d2e7-0a09-4841-a5a5-95dd44f067cb"},
 {"_id": 4,
  "host": "localhost:4444",
  "host_id": "c1466b1b-7b93-481d-8747-4cf5ea32d3c1"}]
```


	*available response representations:*

	  + 200 - if the primary stepdown successfully
	  + 500 - if an error occurred when stepdown primary host

## <a name="rs-arbiters" href="#rs-arbiters">/rs/{repl-id}/arbiters</a>
*Parameters*:
+ **repl-id** - string contains the replica set id

*Methods*:

+ **GET** - return list of all arbiters for ReplicaSet  

    *available response representations:*
    + 200 - application/json 
     Example:  
```javascript
[{"_id": 1,
  "host": "localhost:3334",
  "host_id": "18792b23-269b-4508-a54f-dc47639e26ee"
}]
```

	*available response representations:*

	  + 200 - if the primary stepdown successfully
	  + 500 - if an error occurred when stepdown primary host

## <a name="rs-hidden" href="#rs-hidden">/rs/{repl-id}/hidden</a>
*Parameters*:
+ **repl-id** - string contains the replica set id

*Methods*:

+ **GET** - returl list of all hidden hosts from ReplicaSet  
    *available response representations:*
    + 200 - application/json 
      Example:  
```javascript
[{"_id": 4,
  "host": "localhost:4444",
  "host_id": "dda3d844-3633-4279-bbf5-a79a58661b60"
}]
```

	*available response representations:*

	  + 200 - if the primary stepdown successfully
	  + 500 - if an error occurred when stepdown primary host