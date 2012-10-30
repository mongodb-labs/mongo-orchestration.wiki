+ [/rs](#replica-set)
+ [/rs/{repl-id}](#rs-id)
+ [/rs/members](#rs-members)
+ [/rs/{repl-id}/members/{id}](#rs-members-id)
+ [/rs/{repl-id}/members/{id}/start](#rs-members-id-start)
+ [/rs/{repl-id}/members/{id}/stop](#rs-members-id-stop)
+ [/rs/{repl-id}/members/{id}/restart](#rs-members-id-restart)
+ [/rs/{repl-id}/members/primary](#rs-primary)
+ [/rs/{repl-id}/members/primary/stepdown](#rs-primary-stepdown)
+ [/rs/{repl-id}/members/secondaries](#rs-secondaries)
+ [/rs/{repl-id}/members/arbiters](#rs-arbiters)
+ [/rs/{repl-id}/members/hidden](#rs-hidden)

## <a id="replica-set" href="#replica-set">/rs</a>

[ReplicaSet](http://www.mongodb.org/display/DOCS/Replica+Sets) collection

*Methods*:

+ **POST** - create and get up new ReplicaSet

    Example:
```javascript
{
  "id": "default",  // [optional] replica set name
  "auth_key": "secret phrase"   // [optional]  - authentication key
  "timeout": 300  // [optional] - (default: 300), specify how long, in seconds, a command can take before server times out.
  "members": // list of member config   
     [ {"rsParams": {"hidden":true, "priority":0}}, 
       {"rsParams":{"arbiterOnly":true}}, 
       {}, // use default parameters
       {}  // use default parameters
     ]
}
```

    *available response representations:*
     + 200 - Returned if create replica set was successful

        Example:  
```javascript
{
  "auth_key": "secret phrase",
  "id": "default",
  "members": [{"_id": 0, "host": "EPBYMINW0164T1:1029"},
              {"_id": 1, "host": "EPBYMINW0164T1:1030"},
              {"_id": 2, "host": "EPBYMINW0164T1:1031"},
              {"_id": 3, "host": "EPBYMINW0164T1:1032"}
             ]
}
```
     + 500 - Returned if create replica set was fail 

## <a id="rs-id" href="#rs-id">/rs/{repl-id}</a>
*Parameters*:
+ **repl id** - string contains the replica set id

*Methods*:

+ **GET** -  info about ReplicaSet object  

    *available response representations:*
     + 200 - application/json

    Example:
```javascript
{
   "repl": "repl-02f9818c-0f62-4da6-8a49-7252892ea8bc",
   "auth_key": "secret phrase"  // authentication key
   "members": [{ "id": "member-ef999a01-6dbb-4246-8454-b1002c817ed6",  // member id
		  "uri": "127.0.0.1:3333",  // connection uri
		  "fastsync": false,  // perform fast of full sync.
		  "replIndexPrefetch": "all",  // index prefetch behavior
		  "primary": true,  // is primary
		  "arbiterOnly": false,  // identifies an arbiter
		  "hidden": false,  // identifies an hidden
		  "priority": 5,  // member priority
		  "slaveDelay": 0,  // describes the number of seconds “behind” the master that this replica set member should “lag”.
		  "votes": 1  // controls the number of votes a server has in a replica set election
		 },
                 { "id": "member-2a1790d3-73df-49cd-a619-45e5ea203cea",
		   "uri": "127.0.0.1:3335",
		   "fastsync": false,
		    "replIndexPrefetch": "all",
		    "primary": false,
		    "arbiterOnly": true,
		    "hidden": false,
		    "priority": 0,
		    "slaveDelay": 0,
		    "votes": 1
		 },
                 { "id": "member-c7e9b265-4f18-44f1-9d70-8a0ad244e5e3",
		   "uri": "127.0.0.1:3337",
		   "fastsync": false,
		   "replIndexPrefetch": "all",
		   "primary": false,
		   "arbiterOnly": false,
		   "hidden": false,
		   "priority": 0,
		   "slaveDelay": 0,
		   "votes": 1
		 }
              ]
} 
```
     + 404 - Returned if the ReplicaSet not exist  

+ **DELETE** - remove ReplicaSet
  
	*available response representations:*
 
	  + 204 - Returned if delete was successful 
	  + 400 - Returned if delete was fail 

## <a id="rs-members" href="#rs-members">/rs/{repl-id}/members</a>
*Parameters*:
+ **repl-id** - string contains the replica set id

*Methods*:

+ **POST** - add new nodes to replica set

    Example:
```javascript
{ 
   "nodes": [ { "fastsync": false,  // [optional] - (default: false), perform fast of full sync.
                "replIndexPrefetch": "all",  // [optional] - (default: all),
                "arbiterOnly": false,  // [optional] - (default: true), identifies an arbiter
                "buildIndexes": true,  // [optional] - (default: true), determines whether the *mongod* builds indexes on this member.
                "hidden": false,  // [optinal] - (default: false), identifies an hidden
                "priority": 1,  // [optional] - (defalult: 1), number between 0 and 1000 including decimals.
                "slaveDelay": 0,  // [optional] - (defalult: 0), Describes the number of seconds “behind” the master that this replica set member should "lag".
                "votes": 1  // [optional] - (default: 1), Controls the number of votes a server has in a replica set election.
              },
	      {"arbiterOnly": true},
	      {"votes": 5}, {"votes": 3} 
           ]
}
```


    *available response representations:* 
    + 200 - Returned list of new members 

       Example:  
```javascript
{
  "member-c7e9b265-4f18-44f1-9d70-8a0ad244e5e3": {  // member id
      "uri": "127.0.0.1:3333",  // connection uri
      "fastsync": false,
      "replIndexPrefetch": "all",
      "primary": false,
      "arbiterOnly": false,
      "hidden": false,
      "priority": 0,
      "slaveDelay": 0,
      "votes": 1 },
  "member-ef999a01-6dbb-4246-8454-b1002c817ed6": {
      "uri": "127.0.0.1:3325",
      "fastsync": false,
      "replIndexPrefetch": "all",
      "primary": false,
      "arbiterOnly": true,
      "hidden": false,
      "priority": 0,
      "slaveDelay": 0,
      "votes": 1 },
  "member-14392bc5-2847-4544-8f7c-2d89604489e3": {
      "uri": "127.0.0.1:3636",
      "fastsync": false,
      "replIndexPrefetch": "all",
      "primary": false,
      "arbiterOnly": false,
      "hidden": false,
      "priority": 0,
      "slaveDelay": 0,
      "votes": 5 },
  "member-bde9b8ae-0bfe-414e-b1b4-fc5fd6a23c4d": {
      "uri": "127.0.0.1:2123",
      "fastsync": false,
      "replIndexPrefetch": "all",
      "primary": false,
      "arbiterOnly": false,
      "hidden": false,
      "priority": 0,
      "slaveDelay": 0,
      "votes": 3 },
}
```
    + 500 - Returned if create replica set was fail 

+ **GET** - return list of ReplicaSets members

	*available response representations:*

	  + 200 - application/json 

	    Example:
```javascript
{
  "member-c7e9b265-4f18-44f1-9d70-8a0ad244e5e3": {  // member id
      "uri": "127.0.0.1:3333",  // connection uri
      "fastsync": false,
      "replIndexPrefetch": "all",
      "primary": false,
      "arbiterOnly": false,
      "hidden": false,
      "priority": 0,
      "slaveDelay": 0,
      "votes": 1 },
  "member-ef999a01-6dbb-4246-8454-b1002c817ed6": {
      "uri": "127.0.0.1:3325",
      "fastsync": false,
      "replIndexPrefetch": "all",
      "primary": false,
      "arbiterOnly": true,
      "hidden": false,
      "priority": 0,
      "slaveDelay": 0,
      "votes": 1 },
  "member-14392bc5-2847-4544-8f7c-2d89604489e3": {
      "uri": "127.0.0.1:3636",
      "fastsync": false,
      "replIndexPrefetch": "all",
      "primary": false,
      "arbiterOnly": false,
      "hidden": false,
      "priority": 0,
      "slaveDelay": 0,
      "votes": 5 },
  "member-bde9b8ae-0bfe-414e-b1b4-fc5fd6a23c4d": {
      "uri": "127.0.0.1:2123",
      "fastsync": false,
      "replIndexPrefetch": "all",
      "primary": false,
      "arbiterOnly": false,
      "hidden": false,
      "priority": 0,
      "slaveDelay": 0,
      "votes": 3 },
}
```

	  + 404 - Returned if the ReplicaSet not exist  

## <a id="rs-members-id" href="#rs-members-id">/rs/{repl-id}/members/{member-id}</a>
*Parameters*:
+ **repl-id** - string contains the replica set id
+ **member-id** - string contains the member id

*Methods*:

+ **GET** - info about member
    *available response representations:*
    + 200 - application/json
      Example:
```javascript
{
  "uri": "127.0.0.1:3536",
  "fastsync": false,
  "replIndexPrefetch": "all",
  "primary": false,
  "arbiterOnly": false,
  "hidden": false,
  "priority": 0,
  "slaveDelay": 0,
  "votes": 1
}
```
    + 404 - Returned if the member not exist

+ **PUT** - change member params

    Example:
```javascript
{"votes": 5}
```
    *available response representations:*
    + 200 - application/json
      Example
```javascript
{
  "uri": "127.0.0.1:3536",
  "fastsync": false,
  "replIndexPrefetch": "all",
  "primary": false,
  "arbiterOnly": false,
  "hidden": false,
  "priority": 0,
  "slaveDelay": 0,
  "votes": 5
}
```
    + 500 - Returned if fail  

+ **DELETE** - remove member from replica set (stoped instances and erase all data)
  
	*available response representations:*
 
	  + 204 - Returned if delete was successful 
	  + 400 - Returned if delete was fail 


## <a id="rs-members-id-start" href="#rs-members-id-start">/rs/{repl-id}/members/{member-id}/start</a>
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

## <a id="rs-members-id-stop" href="#rs-members-id-stop">/rs/{repl-id}/members/{member-id}/stop</a>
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

	  + 200 - if the member stoped successfully
	  + 500 - if an error occurred while stop member  


## <a id="rs-members-id-restart" href="#rs-members-id-restart">/rs/{repl-id}/members/{member-id}/restart</a>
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

## <a id="rs-primary" href="#rs-primary">/rs/{repl-id}/members/primary</a>
*Parameters*:
+ **repl-id** - string contains the replica set id

*Methods*:

+ **GET** - return info about primary member

    Example:  
```javascript
{
  "uri": "127.0.0.1:2335",
  "fastsync": false,
  "replIndexPrefetch": "all",
  "primary": true,
  "arbiterOnly": false,
  "hidden": false,
  "priority": 5,
  "slaveDelay": 0,
  "votes": 1
}
```

+ **DELETE** - remove primary host from ReplicaSet   
	*available response representations:*

	  + 204 - Returned if delete was successful
	  + 400 - Returned if delete was fail

## <a id="rs-primary-stepdown" href="#rs-primary-stepdown">/rs/{repl-id}/members/primary/stepdown</a>
*Parameters*:
+ **repl-id** - string contains the replica set id

*Methods*:

+ **PUT** - forces the primary of the replica set to relinquish its status as primary

	*acceptable request representations:*  application/json  

	 Example:
```javascript
{
  "timeout": 120  // [optional] - (default: 300), specify how long, in seconds, a command can take before server times out.
} 
```

	*available response representations:*

	  + 200 - if the primary stepdown successfully
	  + 500 - if an error occurred when stepdown primary host  

## <a id="rs-secondaries" href="#rs-secondaries">/rs/{repl-id}/members/secondaries</a>
*Parameters*:
+ **repl-id** - string contains the replica set id

*Methods*:

+ **GET** - returl list of secondaries hosts
  
    *available response representations:*
    + 200 - application/json 
      Example:  
```javascript
{
  "member-ef999a01-6dbb-4246-8454-b1002c817ed6": {
       "uri": "127.0.0.1:5256",
       "fastsync": false,
       "replIndexPrefetch": "all",
       "primary": false,
       "arbiterOnly": false,
       "hidden": false,
       "priority": 0,
       "slaveDelay": 0,
       "votes": 1 },
  "member-14392bc5-2847-4544-8f7c-2d89604489e3": {
       "uri": "127.0.0.1:2256",
       "fastsync": false,
       "replIndexPrefetch": "all",
       "primary": false,
       "arbiterOnly": false,
       "hidden": false,
       "priority": 0,
       "slaveDelay": 0,
       "votes": 1 },
  "member-bde9b8ae-0bfe-414e-b1b4-fc5fd6a23c4d": {
       "uri": "127.0.0.1:2356",
       "fastsync": false,
       "replIndexPrefetch": "all",
       "primary": false,
       "arbiterOnly": false,
       "hidden": false,
       "priority": 0,
       "slaveDelay": 0,
       "votes": 1 }
}
```

+ **DELETE** - remove all secondaries hosts
 
	*available response representations:*

	  + 204 - Returned if delete was successful
	  + 400 - Returned if delete was fail  


## <a id="rs-arbiters" href="#rs-arbiters">/rs/{repl-id}/members/arbiters</a>
*Parameters*:
+ **repl-id** - string contains the replica set id

*Methods*:

+ **GET** - return list of all arbiters for ReplicaSet  

    *available response representations:*
    + 200 - application/json 
     Example:  
```javascript
{
  "member-ef999a01-6dbb-4246-8454-b1002c817ed6": {
      "uri": "127.0.0.1:2256",
      "fastsync": false,
      "replIndexPrefetch": "all",
      "primary": false,
      "arbiterOnly": true,
      "hidden": false,
      "priority": 0,
      "slaveDelay": 0,
      "votes": 1 },
  "member-14392bc5-2847-4544-8f7c-2d89604489e3": {
      "uri": "127.0.0.1:2253",
      "fastsync": false,
      "replIndexPrefetch": "all",
      "primary": false,
      "arbiterOnly": true,
      "hidden": false,
      "priority": 0,
      "slaveDelay": 0,
      "votes": 1 },
  "member-bde9b8ae-0bfe-414e-b1b4-fc5fd6a23c4d": {
      "uri": "127.0.0.1:2226",
      "fastsync": false,
      "replIndexPrefetch": "all",
      "primary": false,
      "arbiterOnly": true,
      "hidden": false,
      "priority": 0,
      "slaveDelay": 0,
      "votes": 1 }
}
```

+ **DELETE** - remove all ReplicaSets arbiters
 
    *available response representations:*
    + 204 - Returned if delete was successful
    + 400 - Returned if delete was fail

## <a id="rs-hidden" href="#rs-hidden">/rs/{repl-id}/members/hidden</a>
*Parameters*:
+ **repl-id** - string contains the replica set id

*Methods*:

+ **GET** - returl list of all hidden hosts from ReplicaSet  
    *available response representations:*
    + 200 - application/json 
      Example:  
```javascript
{ 
  "member-ef999a01-6dbb-4246-8454-b1002c817ed6": {
      "uri": "127.0.0.1:2226",
      "fastsync": false,
      "replIndexPrefetch": "all",
      "primary": false,
      "arbiterOnly": false,
      "hidden": true,
      "priority": 0,
      "slaveDelay": 0,
      "votes": 1 },
  "member-14392bc5-2847-4544-8f7c-2d89604489e3": {
      "uri": "127.0.0.1:2221",
      "fastsync": false,
      "replIndexPrefetch": "all",
      "primary": false,
      "arbiterOnly": false,
      "hidden": true,
      "priority": 0,
      "slaveDelay": 0,
      "votes": 1 },
  "member-bde9b8ae-0bfe-414e-b1b4-fc5fd6a23c4d": {
      "uri": "127.0.0.1:2223",
      "fastsync": false,
      "replIndexPrefetch": "all",
      "primary": false,
      "arbiterOnly": false,
      "hidden": true,
      "priority": 0,
      "slaveDelay": 0,
      "votes": 1 }
}
```

+ **DELETE** - remove all hidden hosts from ReplicaSet

    *available response representations:*
    + 204 - Returned if delete was successful
    + 400 - Returned if delete was fail