There are two use cases that we have for testing.

1. Integration tests that need to have fine-grained control over the cluster.  This includes things like causing a primary failover, shutting down and restarting a primary/seconardy/mongos, etc.
2. Integration/unit tests that just need a standalone instance, replica set, or shard cluster to be up and running on a known set of ports on localhost. Lots of our tests already assume that mongod(s) is already up and running and just use it.

To handle the second case we would have to provide a way in the orchestration service to specify the expected ports for a given cluster, e.g.

  POST /hosts
  {
    "name": "mongod",  
    "port": 279017
  }

This would allow developers to use the orchestration service locally (a simple WEB UI would be nice!), allow us to re-implement the matrix start/stop scripts (https://jenkins.10gen.com/configfiles/show?id=ScriptBuildStepConfigProvider.1325714887022 and https://jenkins.10gen.com/configfiles/show?id=ScriptBuildStepConfigProvider.1325717666721) using the orchestration service, and still allow integration tests to use the service directly.

To handle different mongo versions, we can do that with environment variables or command line arguments to the service.  
