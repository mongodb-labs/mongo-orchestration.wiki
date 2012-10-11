+ [/rs](#replica-set)
+ [/rs/{id}](#rs-id)
+ [/rs/members](#rs-members)
+ [/rs/{id}/members/{id}](#rs-members-id)
+ [/rs/{id}/members/{id}/start](#rs-members-id-start)
+ [/rs/{id}/members/{id}/stop](#rs-members-id-stop)
+ [/rs/{id}/members/{id}/restart](#rs-members-id-restart)
+ [/rs/{id}/members/primary](#rs-primary)
+ [/rs/{id}/members/primary/stepdown](#rs-primary-stepdown)
+ [/rs/{id}/members/secondaries](#rs-secondaries)
+ [/rs/{id}/members/arbiters](#rs-arbiters)
+ [/rs/{id}/members/hidden](#rs-hidden)

<span id="replica-set"/>
## `/rs`  

[ReplicaSet](http://www.mongodb.org/display/DOCS/Replica+Sets) collection

*Methods*:

+ **POST** - create and get up new ReplicaSet

	*Request Parameters*:

	+ **members** *[optional]* - list of [member config](#rs-member-config)
	+ **timeout** *[optional]*      - (*default*: 300*members), specify how long, in seconds, a command can take before server times out.

	Example:
```json
	    {
	      "members": [
		{"arbiterOnly": true
		},
		{"hidden": true}, {}, {}, {}
		]
	    } 
```

	*available response representations:* 

	  + 200 - Returned if create replica set was successful 

	Response Example:  
           ```json
	    {
	      "repl": "repl-02f9818c-0f62-4da6-8a49-7252892ea8bc"
	    }
           ```
  + 500 - Returned if create replica set was fail  

<span id="rs-id" />
## `/rs/{id}`

*Methods*:

+ **GET** -  info about ReplicaSet object  

	*available response representations:*

	  + 200 - application/json
 
	Example:  
           ```json
	    {
	      "repl": "repl-02f9818c-0f62-4da6-8a49-7252892ea8bc",
	      "members": [
                   {
		       "id": "member-ef999a01-6dbb-4246-8454-b1002c817ed6",
		       "uri": "127.0.0.1:3333",
		       "fastsync": false,
		       "replIndexPrefetch": "all",
		       "primary": true,
		       "arbiterOnly": false,
		       "hidden": false,
		       "priority": 5,
		       "slaveDelay": 0,
		       "votes": 1
		 },
                 {
		       "id": "member-2a1790d3-73df-49cd-a619-45e5ea203cea",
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
                 {     
		       "id": "member-c7e9b265-4f18-44f1-9d70-8a0ad244e5e3",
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

<span id="rs-members"/>
## `/rs/{id}/members`
 
*Methods*:

+ **POST** - add new nodes to replica set
	*Request Parameters*:

	+ list of [member configuration](#rs-member-config) configurations

		member options:<span id="rs-member-config"/>

		+ **fastsync** *[optional]* - (default: false), perform fast of full sync.
		+ **replIndexPrefetch** *[optional]* - (default: all),
		+ **arbiterOnly** *[optional]* - (default: true), identifies an arbiter
		+ **buildIndexes** *[optional]* - (default: true), determines whether the *mongod* builds indexes on this member.
		+ **hidden** *[optinal]* - (default: false), identifies an hidden
		+ **priority** *[optional]* - (defalult: 1), number between 0 and 1000 including decimals.
		+ **slaveDelay** *[optional]* - (defalult: 0), Describes the number of seconds “behind” the master that this replica set member should “lag”.
		+ **votes** *[optional*] - (default: 1), Controls the number of votes a server has in a replica set election.

	Example:
    ```json
	    {"nodes": [
		{},
		{"arbiterOnly": true},
		{"votes": 5}, {"votes": 3} ]
	    }
    ```


	*available response representations:* 

	  + 200 - Returned list of new members 

	Example:  
           ```json
	    {
       "member-c7e9b265-4f18-44f1-9d70-8a0ad244e5e3": {
		       "uri": "127.0.0.1:3333",
		       "fastsync": false,
		       "replIndexPrefetch": "all",
		       "primary": false,
		       "arbiterOnly": false,
		       "hidden": false,
		       "priority": 0,
		       "slaveDelay": 0,
		       "votes": 1
		 },
       "member-ef999a01-6dbb-4246-8454-b1002c817ed6": {
		       "uri": "127.0.0.1:3325",
		       "fastsync": false,
		       "replIndexPrefetch": "all",
		       "primary": false,
		       "arbiterOnly": true,
		       "hidden": false,
		       "priority": 0,
		       "slaveDelay": 0,
		       "votes": 1
		 },
       "member-14392bc5-2847-4544-8f7c-2d89604489e3": {
		       "uri": "127.0.0.1:3636",
		       "fastsync": false,
		       "replIndexPrefetch": "all",
		       "primary": false,
		       "arbiterOnly": false,
		       "hidden": false,
		       "priority": 0,
		       "slaveDelay": 0,
		       "votes": 5
		 },
       "member-bde9b8ae-0bfe-414e-b1b4-fc5fd6a23c4d": {
		       "uri": "127.0.0.1:2123",
		       "fastsync": false,
		       "replIndexPrefetch": "all",
		       "primary": false,
		       "arbiterOnly": false,
		       "hidden": false,
		       "priority": 0,
		       "slaveDelay": 0,
		       "votes": 3
		 },
	    }
           ```

+ **GET** - return list of ReplicaSets members

	*available response representations:*

	  + 200 - application/json 

	Example:
           ```json
	    {
       "member-c7e9b265-4f18-44f1-9d70-8a0ad244e5e3": {
		       "uri": "127.0.0.1:3536",
		       "fastsync": false,
		       "replIndexPrefetch": "all",
		       "primary": false,
		       "arbiterOnly": false,
		       "hidden": false,
		       "priority": 0,
		       "slaveDelay": 0,
		       "votes": 1
		 },
       "member-ef999a01-6dbb-4246-8454-b1002c817ed6": {
		       "uri": "127.0.0.1:3537",
		       "fastsync": false,
		       "replIndexPrefetch": "all",
		       "primary": false,
		       "arbiterOnly": false,
		       "hidden": false,
		       "priority": 0,
		       "slaveDelay": 0,
		       "votes": 1
		 },
       "member-14392bc5-2847-4544-8f7c-2d89604489e3": {
		       "uri": "127.0.0.1:3538",
		       "fastsync": false,
		       "replIndexPrefetch": "all",
		       "primary": false,
		       "arbiterOnly": false,
		       "hidden": false,
		       "priority": 0,
		       "slaveDelay": 0,
		       "votes": 1
		 },
       "member-bde9b8ae-0bfe-414e-b1b4-fc5fd6a23c4d": {
		       "uri": "127.0.0.1:3539",
		       "fastsync": false,
		       "replIndexPrefetch": "all",
		       "primary": false,
		       "arbiterOnly": false,
		       "hidden": false,
		       "priority": 0,
		       "slaveDelay": 0,
		       "votes": 1
		 },
	    }
           ```

	  + 404 - Returned if the ReplicaSet not exist  

<span id="rs-members-id"/>
## `/rs/{id}/members/{id}`

*Methods*:

+ **GET** - info about member

	*Request Parameters:* None

	*available response representations:*

	  + 200 - application/json

	  Response Example

	```json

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

+ **PUT** - change member params

	*Request Parameters:*

	+ **fastsync** *[optional]* - (default: false), perform fast of full sync.
	+ **replIndexPrefetch** *[optional]* - (default: all),
	+ **arbiterOnly** *[optional]* - (default: true), identifies an arbiter
	+ **buildIndexes** *[optional]* - (default: true), determines whether the *mongod* builds indexes on this member.
	+ **hidden** *[optinal]* - (default: false), identifies an hidden
	+ **priority** *[optional]* - (defalult: 1), number between 0 and 1000 including decimals.
	+ **slaveDelay** *[optional]* - (defalult: 0), Describes the number of seconds “behind” the master that this replica set member should “lag”.
	+ **votes** *[optional*] - (default: 1), Controls the number of votes a server has in a replica set election.


    Example:
    ```json
	    {"votes": 5}
    ```

	*available response representations:*

	  + 200 - application/json

	  Response Example

	```json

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


<span id="rs-members-id-start"/>
## `/rs/{id}/members/{id}/start`

*Methods*:

+ **PUT** - get up sleeping member

	*Request Parameters:*

	+ **timeout** *[optional]*      - (*default*: 300), 	specify how long, in seconds, a command can take before server times out.

	Example:
```json
	    {
	      "timeout": 120
	    } 
```


	*available response representations:*

	  + 200 - if the host started successfully
	  + 500 - if an error occurred while start host  



<span id="rs-members-id-stop"/>
## `/rs/{id}/members/{id}/stop`

*Methods*:

+ **PUT** - stop member process

	*Request Parameters:*

	+ **timeout** *[optional]*      - (*default*: 300), 	specify how long, in seconds, a command can take before server times out.

	Example:
```json
	    {
	      "timeout": 120
	    } 
```


	*available response representations:*

	  + 200 - if the member stoped successfully
	  + 500 - if an error occurred while stop member  


<span id="rs-members-id-restart"/>
## `/rs/{id}/members/{id}/restart`

*Methods*:

+ **PUT** - restart member

	*Request Parameters:*

	+ **timeout** *[optional]*      - (*default*: 300), 	specify how long, in seconds, a command can take before server times out.

	Example:
```json
	    {
	      "timeout": 120
	    } 
```


	*available response representations:*

	  + 200 - if the memver restarted successfully
	  + 500 - if an error occurred while restart member  



<span id="rs-primary"/>
## `/rs/{id}/members/primary`

*Methods*:

+ **GET** - return info about primary member

	Example:  
           ```json
	    {
		"host": "ad19921c-6ab9-44f7-9be9-19fd5e89561d",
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

<span id="rs-primary-stepdown"/>
## `/rs/{id}/members/primary/stepdown`

*Methods*:

+ **PUT** - forces the primary of the replica set to relinquish its status as primary

	*acceptable request representations:*  application/json  

	Request Example:
           ```json
	    {
	      "timeout": 300
	    }
           ```
	*available response representations:*

	  + 200 - if the primary stepdown successfully
	  + 500 - if an error occurred when stepdown primary host  

<span id="rs-secondaries"/>
## `/rs/{id}/members/secondaries`

*Methods*:

+ **GET** - returl list of secondaries hosts
 
	*available response representations:*

	  + 200 - application/json 

	Response Example:  
           ```json
	    {
	     "member-ef999a01-6dbb-4246-8454-b1002c817ed6": {
		       "host": "host-ad19921c-6ab9-44f7-9be9-19fd5e89561d",
		       "fastsync": false,
		       "replIndexPrefetch": "all",
		       "primary": false,
		       "arbiterOnly": false,
		       "hidden": false,
		       "priority": 0,
		       "slaveDelay": 0,
		       "votes": 1
		 },
	     "member-14392bc5-2847-4544-8f7c-2d89604489e3": {
		       "host": "host-517ceac1-f8ba-462f-88c7-c82e0603f5a0",
		       "fastsync": false,
		       "replIndexPrefetch": "all",
		       "primary": false,
		       "arbiterOnly": false,
		       "hidden": false,
		       "priority": 0,
		       "slaveDelay": 0,
		       "votes": 1
		 },
	     "member-bde9b8ae-0bfe-414e-b1b4-fc5fd6a23c4d": {
		       "host": "e6294299-643e-400c-b3ed-8f4553db8a87",
		       "fastsync": false,
		       "replIndexPrefetch": "all",
		       "primary": false,
		       "arbiterOnly": false,
		       "hidden": false,
		       "priority": 0,
		       "slaveDelay": 0,
		       "votes": 1
		 }
             }
           ```
	  + 404 - Returned if the ReplicaSet not exist

+ **DELETE** - remove all secondaries hosts
 
	*available response representations:*

	  + 204 - Returned if delete was successful
	  + 400 - Returned if delete was fail  



<span id="rs-arbiters"/>
## `/rs/{id}/members/arbiters`

*Methods*:

+ **GET** - return list of all arbiters for ReplicaSet  

	*available response representations:*

	  + 200 - application/json 

Example:  
           ```json
    {
     "member-ef999a01-6dbb-4246-8454-b1002c817ed6": {
		       "host": "host-ad19921c-6ab9-44f7-9be9-19fd5e89561d",
		       "fastsync": false,
		       "replIndexPrefetch": "all",
		       "primary": false,
		       "arbiterOnly": true,
		       "hidden": false,
		       "priority": 0,
		       "slaveDelay": 0,
		       "votes": 1
		 },
     "member-14392bc5-2847-4544-8f7c-2d89604489e3": {
		       "host": "host-517ceac1-f8ba-462f-88c7-c82e0603f5a0",
		       "fastsync": false,
		       "replIndexPrefetch": "all",
		       "primary": false,
		       "arbiterOnly": true,
		       "hidden": false,
		       "priority": 0,
		       "slaveDelay": 0,
		       "votes": 1
		 },
     "member-bde9b8ae-0bfe-414e-b1b4-fc5fd6a23c4d": {
		       "host": "e6294299-643e-400c-b3ed-8f4553db8a87",
		       "fastsync": false,
		       "replIndexPrefetch": "all",
		       "primary": false,
		       "arbiterOnly": true,
		       "hidden": false,
		       "priority": 0,
		       "slaveDelay": 0,
		       "votes": 1
		 }
    }
           ```
  + 404 - Returned if the ReplicaSet not exist  

+ **DELETE** - remove all ReplicaSets arbiters
 
	*available response representations:*

	  + 204 - Returned if delete was successful
	  + 400 - Returned if delete was fail


<span id="rs-hidden"/>
## `/rs/{id}/members/hidden`

*Methods*:

+ **GET** - returl list of all hidden hosts from ReplicaSet  
	*available response representations:*

	  + 200 - application/json 

	Response Example:  
           ```json
	    { 
            "member-ef999a01-6dbb-4246-8454-b1002c817ed6": {
		       "host": "host-ad19921c-6ab9-44f7-9be9-19fd5e89561d",
		       "fastsync": false,
		       "replIndexPrefetch": "all",
		       "primary": false,
		       "arbiterOnly": false,
		       "hidden": true,
		       "priority": 0,
		       "slaveDelay": 0,
		       "votes": 1
		 },
            "member-14392bc5-2847-4544-8f7c-2d89604489e3": {
		       "host": "host-517ceac1-f8ba-462f-88c7-c82e0603f5a0",
		       "fastsync": false,
		       "replIndexPrefetch": "all",
		       "primary": false,
		       "arbiterOnly": false,
		       "hidden": true,
		       "priority": 0,
		       "slaveDelay": 0,
		       "votes": 1
		 },
            "member-bde9b8ae-0bfe-414e-b1b4-fc5fd6a23c4d": {
		       "host": "e6294299-643e-400c-b3ed-8f4553db8a87",
		       "fastsync": false,
		       "replIndexPrefetch": "all",
		       "primary": false,
		       "arbiterOnly": false,
		       "hidden": true,
		       "priority": 0,
		       "slaveDelay": 0,
		       "votes": 1
		 }
	    }
           ```
  	+ 404 - Returned if the ReplicaSet not exist  

+ **DELETE** - remove all hidden hosts from ReplicaSet
 
	*available response representations:*

	  + 204 - Returned if delete was successful
	  + 400 - Returned if delete was fail


