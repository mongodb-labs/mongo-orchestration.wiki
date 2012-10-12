There are two use cases that we have for testing.

1. Integration tests that need to have fine-grained control over the cluster.  This includes things like causing a primary failover, shutting down and restarting a primary/seconardy/mongos, etc.
2. Integration/unit tests that just need a standalone instance, replica set, or shard cluster to be up and running on a known set of ports on localhost. Lots of our tests already assume that mongod(s) is already up and running and just use it.

To handle the second case we have two choices:

1. Provide a way in the orchestration service to specify the expected ports for a given cluster, e.g.

  POST /hosts
  {
    "name": "mongod",  
    "port": 279017
  }

2. Change all the tests to allow the port to be passed in.

The second option is more invasive to existing tests, so I like the first better if we can make it clean.

This would allow developers to use the orchestration service locally (a simple WEB UI would be nice), allow us to re-implement the matrix using the orchestration service (which defaults to known ports), and allow integration tests to use it directly.

To handle different mongo versions, we can do that with environment variables or command like arguments to the service.  

Basically, to satisfy this requirement, need to be able to write scripts that use the orchestration service that are drop in replacements for the start/stop mongod scripts that are currently configured in jenkins: https://jenkins.10gen.com/configfiles/show?id=ScriptBuildStepConfigProvider.1325714887022 and https://jenkins.10gen.com/configfiles/show?id=ScriptBuildStepConfigProvider.1325717666721.

