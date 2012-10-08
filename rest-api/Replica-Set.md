URI: `/rs`  
Create [ReplicaSet](http://www.mongodb.org/display/DOCS/Replica+Sets) configuration

*Methods*:  
**POST** - create and get up new ReplicaSet

*Request Parameters*:

+ **name** [required]          - name of replica set
+ **secondary** *[optional]*     - number of standart secondary members.
+ **secondaryOnly** *[optional]* - number of [Secondary-Only Members](http://docs.mongodb.org/manual/administration/replica-sets/#replica-set-secondary-only-members).
+ **hidden** *[optional]*        - number of  [Hidden Members](http://docs.mongodb.org/manual/administration/replica-sets/#replica-set-hidden-members).
+ **delayed** *[optional]*       - number of [Delayed Members](http://docs.mongodb.org/manual/administration/replica-sets/#replica-set-delayed-members).
+ **arbiters** *[optional]*      - number of [Arbiters](http://docs.mongodb.org/manual/administration/replica-sets/#replica-set-arbiters).
+ **nonVoting** *[optional]*      - number of [Non-Voting Members](http://docs.mongodb.org/manual/administration/replica-sets/#replica-set-non-voting-members).
+ **timeout** *[optional]*      - (*default*: 320), specify how long, in seconds, a command can take before server times out.

Example:

    {
      "name": "repl-1",
      "secondary": 3,
      "nonVoting": 1,
      "hidden": 2,
      "secondaryOnly": 1,
      "timeout": 600
    }

    members: 8 = 1(master) + 3(secondary) + 1(nonvoting) + 2(hidden) + 1(secondaryOnly)


*available response representations:* 

  + 200 - Returned if create replica set was successful 

Example:  

    {
      "name": "repl-1",
      "master": {"id": "fg256ed5-9a18-4489-9590-423062ec7c87", "uri": "rsm1:2212"},
      "secondary": [
            {"id": "cf226ed5-9a17-4469-9588-472062ec7c87", "uri": "rs345:2212"},
            {"id": "ad19921c-6ab9-44f7-9be9-19fd5e89561d", "uri": "rs5:2212"}
          ],
      "nonVoting": [{"id": "cf226ed5-9a18-4489-9590-423062ec7c87", "uri": "rs344:2212"}]
    }

  + 500 - Returned if create replica set was fail  


URI: `/rs/{id}`

*Methods*:  
**GET** - return info about ReplicaSet object  

*available response representations:*

  + 200 - application/json
 
Example:  

    {
      "name": "repl-1",
      "master": {"id": "fg256ed5-9a18-4489-9590-423062ec7c87", "uri": "rsm1:2212"},
      "secondary": [
            {"id": "cf226ed5-9a17-4469-9588-472062ec7c87", "uri": "rs345:2212"},
            {"id": "ad19921c-6ab9-44f7-9be9-19fd5e89561d", "uri": "rs5:2212"}
          ],
      "nonVoting": [{"id": "cf226ed5-9a18-4489-9590-423062ec7c87", "uri": "rs344:2212"}]
    }

  + 404 - Returned if the ReplicaSet not exist  

**DELETE** - remove ReplicaSet
  
*available response representations:*
 
  + 204 - Returned if delete was successful 
  + 400 - Returned if delete was fail 


#### RS Hosts ####
URI: `/rs/{id}/hosts`
 
*Methods*:

**GET** - return list of ReplicaSets hosts

*available response representations:*

  + 200 - application/json 

Example:  

    {
      "master": {"id": "fg256ed5-9a18-4489-9590-423062ec7c87", "uri": "rsm1:2212"},
      "secondary": [
            {"id": "cf226ed5-9a17-4469-9588-472062ec7c87", "uri": "rs345:2212"},
            {"id": "ad19921c-6ab9-44f7-9be9-19fd5e89561d", "uri": "rs5:2212"}
          ],
      "nonVoting": [{"id": "cf226ed5-9a18-4489-9590-423062ec7c87", "uri": "rs344:2212"}]
    }

  + 404 - Returned if the ReplicaSet not exist  


URI: `/rs/{id}/hs`  
see [Host](hosts) Collection
  
URI: `/rs/{id}/hs/{id}`  
see [Host Object](host)  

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

