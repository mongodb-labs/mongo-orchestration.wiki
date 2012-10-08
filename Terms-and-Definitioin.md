### Type of Collections ###
+ **hs** - Hosts
+ **ms** - Master-Slave (each *ms* contains one *hs* collection)
+ **rs** - ReplicaSet (each *rs* contains one *hs* collection)
+ **sd** - Shard (each *sd* contains at least one *rs* collection)

ReplicaSet *rs*, Shard *sd* and Master-Slave *ms* collections should contains Hosts *hs* collection.  
Shard *sd* collection should contain at least one *rs* collection.  

### Host object ###
Most of requests return a host object as result.
Host object is a *mongod* or *mongos* process.

#### Host Object Command ####
+ **start**   -   get up host
+ **stop**    -   stop host (data doesn't remove)
+ **restart** -   restart host

##### Stop vs DELETE #####
Command `stop` stoped host, but doesn't remove any items from file system.  
Method `DELETE` stoped host and remove hosts items from file system (log file, db folder, ...)
