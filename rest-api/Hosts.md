URI: `/hs`  
Create new mongo instance  

*Methods*:  
**POST**    - create and get up new host 

*Request Parameters:*
 
+ **name** [required]      - name of process (mongod, mongos)
+ **auth_key** *[optional]*  - authentication key
+ **timeout** *[optional]*   - (default: 320) specify how long, in seconds, a command can take before server times out.
+ **options** *[optional]*   - configuration options ([mongo docs](http://docs.mongodb.org/manual/reference/configuration-options/))

Request Example:  

    {
     "name": "mongod",
     "auth_key": "auth key",
     "timeout": 300,
     "options": {
          "nojournal": true,
          "smallfiles": true,
          "replicaSet": "repl-one",
          "fastsync": true,
          "chunkSize": 20
      }
    }

*available response representations:*

  + 200 - Returned if create host was successful (return [host object](host))  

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

  + 500 - Returned if create host was fail  

