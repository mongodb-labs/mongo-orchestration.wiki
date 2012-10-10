##Index

+ [/rs](#replica-set)
+ [/rs/{id}](#rs-id)
+ [/rs/members](#rs-members)
+ [/rs/{id}/members/{id}](#rs-members-id)
+ [/rs/{id}/members/primary](#rs-primary)
+ [/rs/{id}/primary/stepdown](#rs-primary-stepdown)
+ [/rs/{id}/secondaries](#rs-secondaries)
+ [/rs/{id}/arbiters](#rs-arbiters)
+ [/rs/{id}/hidden](#rs-hidden)

## Replica Set
<span id="replica-set"/>
### URI: `/rs`  

[ReplicaSet](http://www.mongodb.org/display/DOCS/Replica+Sets) collection

*Methods*:

+ **POST** - create and get up new ReplicaSet

	*Request Parameters*:

	+ **members** *[optional]* - list of [members](#rs-members) ids
	+ **cfg** *[optional]* - list of [member configuration](#rs-member-config)
	+ **timeout** *[optional]*      - (*default*: 320), specify how long, in seconds, a command can take before server times out.

	Example:
```json
	    {
	      "members": ["member1", "member2", "member3"],
	      "cfg": [
		{"host": 		"ad19921c-6ab9-44f7-9be9-19fd5e89561d",
		"arbiterOnly": true
		},
		{"hostCfg": 
			{
			"name": "mongod",
			 "auth_key": "auth key",
			 "timeout": 300,
			 "options": {
			      "nojournal": true,
			      "smallfiles": true
				  }
			},
                   "hidden": true
		}
		]
	    } 
```


	*available response representations:* 

	  + 200 - Returned if create replica set was successful 

	Response Example:  
           ```json
	    {
	      "name": "repl-1"
	    }
           ```
  + 500 - Returned if create replica set was fail  

<span id="rs-id" />
### URI: `/rs/{id}`

*Methods*:

+ **GET** -  info about ReplicaSet object  

	*available response representations:*

	  + 200 - application/json
 
	Example:  
           ```json
	    {
	      "name": "repl-1",
	      "members": ["member1", "member2", "member3"]
	    }
           ```
	  + 404 - Returned if the ReplicaSet not exist  

+ **DELETE** - remove ReplicaSet
  
	*available response representations:*
 
	  + 204 - Returned if delete was successful 
	  + 400 - Returned if delete was fail 

<span id="rs-members"/>
## RS Members

### URI: `/rs/{id}/members`
 
*Methods*:

+ **POST** - add new node to replica set
	*Request Parameters*:

	+ list of [member configuration](#rs-member-config) configurations

		member options:<span id="rs-member-config"/>

		+ **host** *[optional]* - [host](hosts#host) id
                  + **hostCfg** *[optional]* - [host](hosts#host) config
		+ **fastsync** *[optional]* - (default: false), perform fast of full sync.
		+ **replIndexPrefetch** *[optional]* - (default: all),
		+ **arbiterOnly** *[optional]* - (default: true), identifies an arbiter
		+ **buildIndexes** *[optional]* - (default: true), determines whether the *mongod* builds indexes on this member.
		+ **hidden** *[optinal]* - (default: false), identifies an hidden
		+ **priority** *[optional]* - (defalult: 1), number between 0 and 1000 including decimals.
		+ **tags** *[optional]* - (default: none), Used to represent arbitrary values for describing or tagging members for the purposes of extending write concern to allow configurable data center awareness.
		+ **slaveDelay** *[optional]* - (defalult: 0), Describes the number of seconds “behind” the master that this replica set member should “lag”.
		+ **votes** *[optional*] - (default: 1), Controls the number of votes a server has in a replica set election.

	Example:
    ```json
	    {"nodes": [                
		    {"hostCfg": 
			{
			"name": "mongod",
			 "auth_key": "auth key",
			 "timeout": 300,
			 "options": {
			      "nojournal": true,
			      "smallfiles": true
				  }
			}
		},
		{"host": "ad14521c-645b9-dff7-9be9-19fd5e45561d"		
		},
		{"host": "ad19921c-6ab9-44f7-9be9-19fd5e89561d",
		"arbiterOnly": true
		} ]
	    }
    ```


	*available response representations:* 

	  + 200 - Returned list of process result for each member 

	Example:  
           ```json
	    {
	        "result": [true, false, true]      
	    }
           ```

+ **GET** - return list of ReplicaSets members

	*available response representations:*

	  + 200 - application/json 

	Example:  
           ```json
	    {
	      "members": ["member1", "member2", "member3"]
	    }
           ```
	  + 404 - Returned if the ReplicaSet not exist  

<span id="rs-members-id"/>
### URI: `/rs/{id}/members/{id}`

*Methods*:

+ **GET** - info about member

	*Request Parameters:* None

	*available response representations:*

	  + 200 - application/json

	  Response Example

	```json

	{
	"member1": {
		"host": "ad19921c-6ab9-44f7-9be9-19fd5e89561d",
		"fastsync": false,
		"replIndexPrefetch": "all",
		"primary": true,
		"arbiterOnly": false,
		"hidden": false,
		"priority": 5,
		"tags", "",
		"slaveDelay": 0,
		"votes": 1
		},
	"member2": {"host": 	"dg13421c-6ab9-44f7-9be9-19fd5e89561d",
		"fastsync": false,
		"replIndexPrefetch": "all",
		"primary": false,
		"arbiterOnly": false,
		"hidden": false,
		"priority": 2,
		"tags", "",
		"slaveDelay": 0,
		"votes": 1
		},
	"member3": {"host": "rt13421c-dab9-44f7-9be9-19fd5e89561d",
		"fastsync": false,
		"replIndexPrefetch": "all",
		"primary": false,
		"arbiterOnly": false,
		"hidden": false,
		"priority": 1,
		"tags", "",
		"slaveDelay": 0,
		"votes": 1
		}
	}
	```

## RS Primary 
<span id="rs-primary"/>
### URI: `/rs/{id}/members/primary`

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
		"tags", "",
		"slaveDelay": 0,
		"votes": 1
	    }
           ```

+ **DELETE** - remove primary host from ReplicaSet   
	*available response representations:*

	  + 204 - Returned if delete was successful
	  + 400 - Returned if delete was fail

<span id="rs-primary-stepdown"/>
### URI: `/rs/{id}/primary/stepdown`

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


## RS Secondaries
<span id="rs-secondaries"/>
### URI: `/rs/{id}/secondaries`

*Methods*:

+ **GET** - returl list of secondaries hosts
 
	*available response representations:*

	  + 200 - application/json 

	Response Example:  
           ```json
	    {
	     "secondaries": [{"id":
	      "cf226ed5-9a17-4469-9588-472062ec7c87", "uri": 	"rs345:2212"},
	      {"id": "ad19921c-6ab9-44f7-9be9-19fd5e89561d", "uri": "rs5:2212"}]
             }
           ```
	  + 404 - Returned if the ReplicaSet not exist

+ **DELETE** - remove all secondaries hosts
 
	*available response representations:*

	  + 204 - Returned if delete was successful
	  + 400 - Returned if delete was fail  



## RS Arbiters
<span id="rs-arbiters"/>
### URI: `/rs/{id}/arbiters`

*Methods*:

+ **GET** - return list of all arbiters for ReplicaSet  

	*available response representations:*

	  + 200 - application/json 

Example:  
           ```json
    {
      "arbiters": [
      {"id": "cf226ed5-9a17-4469-9588-472062ec7c87", "uri": "rs345:2212"},
      {"id": "ad19921c-6ab9-44f7-9be9-19fd5e89561d", "uri": "rs5:2212"} ]
    }
           ```
  + 404 - Returned if the ReplicaSet not exist  

+ **DELETE** - remove all ReplicaSets arbiters
 
	*available response representations:*

	  + 204 - Returned if delete was successful
	  + 400 - Returned if delete was fail



## RS Hidden
<span id="rs-hidden"/>
### URI: `/rs/{id}/hidden`

*Methods*:

+ **GET** - returl list of all hidden hosts from ReplicaSet  
	*available response representations:*

	  + 200 - application/json 

	Response Example:  
           ```json
	    { "hidden": [      
	      {"id": "cf226ed5-9a17-4469-9588-472062ec7c87", "uri": "rs345:2212"},
	      {"id": "ad19921c-6ab9-44f7-9be9-19fd5e89561d", "uri": "rs5:2212"} ]
	    }
           ```
  	+ 404 - Returned if the ReplicaSet not exist  

+ **DELETE** - remove all hidden hosts from ReplicaSet
 
	*available response representations:*

	  + 204 - Returned if delete was successful
	  + 400 - Returned if delete was fail


