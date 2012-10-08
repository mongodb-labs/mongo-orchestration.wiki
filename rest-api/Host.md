URI: `/hs/{id}`

*Methods*:  
**GET**     - returns info about host

*Request Parameters:* None

*available response representations:*

  + 200 - application/json  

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

  + 404 - Returned if the host does not exist  

**DELETE**  - remove host with all data (log file, db files, ...)

*Request Parameters:* None

*available response representations:*

  + 204 - Returned if delete was successful
  + 400 - Returned if delete was fail 

 
URI: `/hs/{id}/start`

Get up existing host.

*Methods*:  
**PUT** - get up host  

*Request Parameters*:  
**timeout** *[optional]* - specify how long, in seconds, a command can take before server times out.  


Example:

    {
      "timeout": 300
    }
*available response representations:*

  + 200 - if the host started successfully
  + 500 - if an error occurred when start host  


URI: `/hs/{id}/stop`

Stop existing host.

*Methods*:  
**PUT** - stop host (data files don't remove)  

*Request Parameters*:  
**timeout** *[optional]* - specify how long, in seconds, a command can take before server times out.  


Example:

    {
      "timeout": 300
    }
*available response representations:*

  + 200 - if the host stoped successfully
  + 500 - if an error occurred when stop host  



URI: `/hs/{id}/restart`

Restart existing host

*Methods*:  
**PUT** - restart host  

*Request Parameters*:  
**timeout** *[optional]* - specify how long, in seconds, a command can take before server times out.  


Example:

    {
      "timeout": 300
    }
*available response representations:*

  + 200 - if the host restarted successfully
  + 500 - if an error occurred when restart host  

