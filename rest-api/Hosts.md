##Index
+ [/hosts](#hosts)
+ [/host/{id}](#host)
+ [/hs/{id}/start](#host-start)
+ [/hs/{id}/stop](#host-stop)
+ [/hs/{id}/restart](#host-restart)

##Hosts
<span id="hosts"/>
### URI: `/hosts`  
Collections contains all created hosts

*Methods*:

+ **POST**    - create and get up new host 

*Request Parameters:*
 
+ **name** [required]      - name of process (mongod, mongos)
+ **auth_key** *[optional]*  - authentication key
+ **timeout** *[optional]*   - (default: 320) specify how long, in seconds, a command can take before server times out.
+ **options** *[optional]*   - configuration options ([mongo docs](http://docs.mongodb.org/manual/reference/configuration-options/))

	supported options:

	+ **objcheck** *[optional]* - (default: true), force mongod to validate all requests from clients 
	+ **journal** *[optional]* - (default: true), enable operation journaling
	+ **journalCommitInterval** *[optional]* - (default: 100), maximum amount of time (milliseconds) for *mongod* to allow between journal operations.
	+ **nojournal** *[optional]* - (default: false), disable durability journaling.
	+ **noprealloc** *[optional]* - (default: false), disable the preallocation of data files.
	+ **notablescan** *[optional]* - (default: false), forbid operations that require a table scan.
	+ **nssize** *[optional]* - (default: 16), default size for all newly created namespace files in megabytes
	+ **smallfiles** *[optional]* - (defalult: false), use a smaller default data file size.
	+ **syncdelay** *[optional]* - (default: 60), maximum number of seconds between flushes of pending writes to disk.

Request Example:  
    ```json
    {
     "name": "mongod",
     "auth_key": "auth key",
     "timeout": 300,
     "options": {
          "nojournal": true,
          "smallfiles": true
      }
    }
    ```

*available response representations:*

  + 200 - Returned if create host was successful (return [host object](#host))  

Response Example:  
    ```json
    {
      "id": "ad19921c-6ab9-44f7-9be9-19fd5e89561d",
      "uri": "192.168.1.0:2233",
      "statuses": {"primary": true, "mongos": false, "locked": false},
      "serverInfo": {"sysInfo": "Linux ip-10-2-29-40 2.6.21.7-2.ec2.v1.2.fc8xen #1 SMP Fri Nov 20 17:48:28 EST 2009 x86_64 BOOST_LIB_VERSION=1_49", 
                  "version": "2.2.0", "debug": false, "maxBsonObjectSize": 16777216, "bits": 64, 
                  "gitVersion": "f5e83eae9cfbec7fb7a071321928f00d1b0c5207"},
      "procInfo": {"name": "mongod", "alive": true, "params": {}}
    }
    ```

  + 500 - Returned if create host was fail  

<span id="host"/>
### URI: `/host/{id}`

*Methods*:

+ **GET**     - info about host

	*Request Parameters:* None

	*available response representations:*

	  + 200 - application/json  

	Response Example:  
    ```json
        {
        "id": "ad19921c-6ab9-44f7-9be9-19fd5e89561d",
        "uri": "192.168.1.0:2233",
        "statuses": {"primary": true, "mongos": false, "locked": false},
        "serverInfo": {"sysInfo": "Linux ip-10-2-29-40 2.6.21.7-2.ec2.v1.2.fc8xen #1 SMP Fri Nov 20 17:48:28 EST 2009 x86_64 BOOST_LIB_VERSION=1_49", 
                  "version": "2.2.0", "debug": false, "maxBsonObjectSize": 16777216, "bits": 64, 
                  "gitVersion": "f5e83eae9cfbec7fb7a071321928f00d1b0c5207"},
        "procInfo": {"name": "mongod", "alive": true, "params": {}}
        }
    ```

	  + 404 - Returned if the host does not exist  

+ **DELETE**  - remove host with all data (log file, db files, ...)

	*Request Parameters:* None

	*available response representations:*

	  + 204 - Returned if delete was successful
	  + 400 - Returned if delete was fail 

<span id="host-start"/> 
### URI: `/hs/{id}/start`

Get up host.

*Methods*:

+ **PUT** - get up host  

*Request Parameters*:

+ **timeout** *[optional]* - specify how long, in seconds, a command can take before server times out.  


Example:
    ```json
    {
      "timeout": 300
    }
    ```

*available response representations:*

  + 200 - if the host started successfully
  + 500 - if an error occurred when start host  


<span id="host-stop"/>
### URI: `/hs/{id}/stop`

Stop host.

*Methods*:

+ **PUT** - stop host (data files don't remove)  

*Request Parameters*:

+ **timeout** *[optional]* - specify how long, in seconds, a command can take before server times out.  


Example:
    ```json
    {
      "timeout": 300
    }
    ```

*available response representations:*

  + 200 - if the host stoped successfully
  + 500 - if an error occurred when stop host  


<span id="host-restart"/>
### URI: `/hs/{id}/restart`

Restart host

*Methods*:

+ **PUT** - restart host  

*Request Parameters*:

+ **timeout** *[optional]* - specify how long, in seconds, a command can take before server times out.  

Example:
    ```json
    {
      "timeout": 300
    }
    ```

*available response representations:*

  + 200 - if the host restarted successfully
  + 500 - if an error occurred when restart host  

