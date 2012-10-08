URI: `/ms`  
Create [Master-Slave](http://www.mongodb.org/display/DOCS/Master+Slave) configuration  

*Methods*:  
**POST** - create new [Master-Slave](http://www.mongodb.org/display/DOCS/Master+Slave) configuration  

*Parameters*:  
**number** [required]       - number of members (one of those - master, others - slaves)  
**timeout** *[optional]*      - (*default*: 320), specify how long, in seconds, a command can take before server times out.  
**slavedelay** *[optional]*  - delay (in seconds) to be used  when applying master ops to slave  
**autoresync** *[optional]*   - (*default*: true), automatically resync if slave data is stale  


Example:

    {
      "number": 5,
      "timeout": 320,
      "slavedelay": 120,
      "autoresync": true
    }


*available response representations:*

  + 200 - Returned if create Master-Slave was successful 

Response Example:  

    {
      "master": { "id": "ad19921c-6ab9-44f7-9be9-19fd5e89561d",
                  "uri": "s1133:27018"
                  },
      "slaves": [
                  { "id": "cf226ed5-9a17-4469-9588-472062ec7c87",
                    "uri": "s1733:27018"
                  },
                  {
                    "id": "ad19921c-6ab9-44f7-9be9-19fd5e89561d",
                    "uri": "s1833:27018"
                  }
                ] 
    }

  + 500 - Returned if create Master-Slave was fail  


URI: `/ms/{id}`

*Methods*:  
**GET**     - returns info about Master-Slave configuration

*available response representations:*

  + 200 - application/json 

Example:  

    {
      "master": { "id": "ad19921c-6ab9-44f7-9be9-19fd5e89561d",
                  "uri": "s1133:27018"
                  },
      "slaves": [
                  { "id": "cf226ed5-9a17-4469-9588-472062ec7c87",
                    "uri": "s1733:27018"
                  },
                  {
                    "id": "ad19921c-6ab9-44f7-9be9-19fd5e89561d",
                    "uri": "s1833:27018"
                  }
                ] 
    }

  + 404 - Returned if the Master-Slave not exist  

**DELETE** - remove Master-Slave configuration.

*available response representations:*

  + 204 - Returned if delete was successful 
  + 400 - Returned if delete was fail 

  
#### MS Hosts ####

URI: `/ms/{id}/hs`  
Return Master-Slave's members
see [Host](hosts) Collection


URI: `/ms/{id}/hs/{id}`  
see [Host Object](host)  
