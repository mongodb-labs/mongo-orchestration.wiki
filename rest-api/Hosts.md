+ [/hosts](#hosts)
+ [/hosts/{host-id}](#host)
+ [/hosts/{host-id}/start](#host-start)
+ [/hosts/{host-id}/stop](#host-stop)
+ [/hosts/{host-id}/restart](#host-restart)

<span id="hosts"/>
## <a id="hosts" href="#hosts">/hosts</a>
Collections contains all created hosts

*Methods*:

+ **POST**    - create and get up new host 

    Example:  
```javascript
{
  "name": "mongod",  // [required]      - name of process (mongod, mongos)
  "auth_key": "auth key",  // [optional]  - authentication key
  "timeout": 300,  // (default: 320) specify how long, in seconds, a command can take before server times out.
}
```

  *available response representations:*  
  + 200 - Returned if create host was successful (return [host object](#host))  
    Example:  
```javascript
{
    "id": "ad19921c-6ab9-44f7-9be9-19fd5e89561d",  // host id
    "uri": "192.168.1.0:2233",  // connection string
    "statuses": {"primary": true, "mongos": false, "locked": false},  // host statuses
    "serverInfo":   // information about the MongoDB server
        {"sysInfo": "Linux ip-10-2-29-40 2.6.21.7-2.ec2.v1.2.fc8xen #1 SMP Fri Nov 20 17:48:28 EST 2009 x86_64 BOOST_LIB_VERSION=1_49", 
         "version": "2.2.0", "debug": false, "maxBsonObjectSize": 16777216, "bits": 64, 
         "gitVersion": "f5e83eae9cfbec7fb7a071321928f00d1b0c5207"
        },
    "procInfo": {"name": "mongod", "params": {}}  // information about the host instance
}
```
  + 500 - Returned if create host was fail  

## <a id="host" href="#host">/hosts/{host-id}</a>

*Methods*:

+ **GET**     - info about host

  *available response representations:*
  + 200 - application/json  

  Example:  
```javascript
{
  "id": "ad19921c-6ab9-44f7-9be9-19fd5e89561d",
  "uri": "192.168.1.0:2233",
  "statuses": {"primary": true, "mongos": false, "locked": false},
  "serverInfo": {"sysInfo": "Linux ip-10-2-29-40 2.6.21.7-2.ec2.v1.2.fc8xen #1 SMP Fri Nov 20 17:48:28 EST 2009 x86_64 BOOST_LIB_VERSION=1_49", 
  "version": "2.2.0", "debug": false, "maxBsonObjectSize": 16777216, "bits": 64, 
  "gitVersion": "f5e83eae9cfbec7fb7a071321928f00d1b0c5207"},
  "procInfo": {"name": "mongod", "params": {}}
}
```
  + 404 - Returned if the host does not exist  


+ **DELETE**  - remove host with all data (log file, db files, ...)

    *available response representations:*
    + 204 - Returned if delete was successful
    + 400 - Returned if delete was fail 
    + 404 - Returned if the host does not exist  

## <a id="host-start" href="#host-start">/hosts/{id}/start</a>
Get up host.

*Methods*:

+ **PUT** - get up host  

    Example:
```javascript
{
  "timeout": 300  // [optional] - specify how long, in seconds, a command can take before server times out.
}
```

    *available response representations:*
    + 200 - if the host started successfully
    + 500 - if an error occurred when start host  
    + 404 - Returned if the host does not exist  

## <a id="host-stop" href="#host-stop">/hosts/{id}/stop</a>
Stop host.

*Methods*:
+ **PUT** - stop host (data files don't remove)  

    Example:
```javascript
{
  "timeout": 300  // [optional] - specify how long, in seconds, a command can take before server times out.
}
```

    *available response representations:*
     + 200 - if the host stoped successfully
     + 500 - if an error occurred when stop host  
     + 404 - Returned if the host does not exist  

## <a id="host-restart" href="#host-restart">/hosts/{id}/restart</a>
Restart host

*Methods*:
+ **PUT** - restart host  

    Example:
```javascript
{
  "timeout": 300  // [optional] - specify how long, in seconds, a command can take before server times out.
}
```
    *available response representations:*
     + 200 - if the host restarted successfully
     + 500 - if an error occurred when restart host  
     + 404 - Returned if the host does not exist  