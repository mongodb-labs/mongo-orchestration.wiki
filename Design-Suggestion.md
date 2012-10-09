- /hosts
- /hosts/{id} #get information, delete a host
- /hosts/{id}/stop #put host to a sleep
- /hosts/{id}/start #put back

- /rs #post to create new replica set
- /rs/{id} #get rs information
- /rs/{id}/members #post to add new node with params, 
- /rs/{id}/members/{id} #get information about specific node, #put to update node with params, #delete to remove node from cluster 
- /rs/{id}/members/primary
- /rs/{id}/members/primary/stepdown
- /rs/{id}/members/secondaries
- /rs/{id}/members/arbiters
- /rs/{id}/members/hidden

