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


	*available response representations:* 

	  + 200 - Returned if create replica set was successful 

	Response Example:  

	    {
	      "name": "repl-1"
	    }

  + 500 - Returned if create replica set was fail  


### URI: `/rs/{id}`

*Methods*:

+ **GET** -  info about ReplicaSet object  

	*available response representations:*

	  + 200 - application/json
 
	Example:  

	    {
	      "name": "repl-1",
	      "master": {"id": 	"fg256ed5-9a18-4489-9590-423062ec7c87", "uri": "rsm1:2212"},
	      "secondary": [
         	   {"id": "cf226ed5-9a17-4469-9588-472062ec7c87", "uri": "rs345:2212"},
	            {"id": "ad19921c-6ab9-44f7-9be9-19fd5e89561d", "uri": "rs5:2212"}
	          ],
	      "nonVoting": [{"id": 	"cf226ed5-9a18-4489-9590-423062ec7c87", "uri": "rs344:2212"}]
	    }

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

	    {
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
		}
	    }


	*available response representations:* 

	  + 200 - Returned if create replica set was successful 

	Example:  

	    {
	      
	    }


+ **GET** - return list of ReplicaSets members

	*available response representations:*

	  + 200 - application/json 

	Example:  

	    {
	      
	    }

	  + 404 - Returned if the ReplicaSet not exist  




#### RS Primary ####

URI: `/rs/{id}/primary`

*Methods*:  
**GET** - return primary [host](host) of ReplicaSet  

Example:  

    {
    "id": "ad19921c-6ab9-44f7-9be9-19fd5e89561d",
    "uri": "192.168.1.0:2233",
    "statuses": {"primary": true, "mongos": false, "locked": false},
    "serverInfo": {"sysInfo": "Linux ip-10-2-29-40 2.6.21.7-2.ec2.v1.2.fc8xen #1 SMP Fri Nov 20 17:48:28 EST 2009 x86_64 BOOST_LIB_VERSION=1_49", 
                  "version": "2.2.0", "debug": False, "maxBsonObjectSize": 16777216, "bits": 64, 
                  "gitVersion": "f5e83eae9cfbec7fb7a071321928f00d1b0c5207"},
    "procInfo": {"name": "mongod", "alive": true, params: {}}
    }


**DELETE** - remove primary host of ReplicaSet   

URI: `/rs/{id}/primary/stepdown`

*Methods*:  
**PUT** - forces the primary of the replica set to relinquish its status as primary  
*acceptable request representations:*  application/json  

Request Example:

    {
      "timeout": 300
    }
*available response representations:*

  + 200 - if the primary stepdown successfully

Response Example:  

    {
    "id": "ad19921c-6ab9-44f7-9be9-19fd5e89561d",
    "uri": "192.168.1.0:2233",
    "statuses": {"primary": true, "mongos": false, "locked": false},
    "serverInfo": {"sysInfo": "Linux ip-10-2-29-40 2.6.21.7-2.ec2.v1.2.fc8xen #1 SMP Fri Nov 20 17:48:28 EST 2009 x86_64 BOOST_LIB_VERSION=1_49", 
                  "version": "2.2.0", "debug": False, "maxBsonObjectSize": 16777216, "bits": 64, 
                  "gitVersion": "f5e83eae9cfbec7fb7a071321928f00d1b0c5207"},
    "procInfo": {"name": "mongod", "alive": true, params: {}}
    }

  + 500 - if an error occurred when stepdown primary host  


`/rs/{id}/primary/start`  
`/rs/{id}/primary/stop`  
`/rs/{id}/primary/restart`  
see [Host Object](host)  

#### RS Secondaries ####
URI: `/rs/{id}/secondaries`

*Methods*:  
**GET** - returl list of secondaries hosts
 
*available response representations:*

  + 200 - application/json 

Example:  

    {
      {"id": "cf226ed5-9a17-4469-9588-472062ec7c87", "uri": "rs345:2212"},
      {"id": "ad19921c-6ab9-44f7-9be9-19fd5e89561d", "uri": "rs5:2212"}
    }

  + 404 - Returned if the ReplicaSet not exist

**DELETE** - remove all secondaries hosts
 
*available response representations:*

  + 204 - Returned if delete was successful
  + 400 - Returned if delete was fail  


URI: `/rs/{id}/secondaries/random`

*Methods*:  
**GET** - return random [Host Object](host) from secondaries  

URI: `/rs/{id}/secondaries/{id}`

*Methods*:  
**GET** -return [Host Object](host) from secondaries  

#### RS Arbiters ####
URI: `/rs/{id}/arbiters`

*Methods*:  
**GET** - return list of all arbiters for ReplicaSet  
*available response representations:*

  + 200 - application/json 

Example:  

    {
      {"id": "cf226ed5-9a17-4469-9588-472062ec7c87", "uri": "rs345:2212"},
      {"id": "ad19921c-6ab9-44f7-9be9-19fd5e89561d", "uri": "rs5:2212"}
    }

  + 404 - Returned if the ReplicaSet not exist  

**DELETE** - remove all ReplicaSets arbiters
 
*available response representations:*

  + 204 - Returned if delete was successful
  + 400 - Returned if delete was fail

URI: `/rs/{id}/arbiters/random`

*Methods*:  
**GET** -return random [Host Object](host) from arbiters  

URI: `/rs/{id}/arbiters/{id}`

*Methods*:  
**GET** -return [Host Object](host) from arbiters  

#### RS Hidden ####
URI: `/rs/{id}/hidden`

*Methods*:  
**GET** - returl list of all hidden hosts from ReplicaSet  
*available response representations:*

  + 200 - application/json 

Example:  

    {
      {"id": "cf226ed5-9a17-4469-9588-472062ec7c87", "uri": "rs345:2212"},
      {"id": "ad19921c-6ab9-44f7-9be9-19fd5e89561d", "uri": "rs5:2212"}
    }

  + 404 - Returned if the ReplicaSet not exist  

**DELETE** - remove all hidden hosts from ReplicaSet
 
*available response representations:*

  + 204 - Returned if delete was successful
  + 400 - Returned if delete was fail


URI: `/rs/{id}/hidden/random`

*Methods*:  
**GET** - return random [Host Object](host) from hidden  

