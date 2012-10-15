## Points

- Main point, that we need a drop in replacement for what we use now for the matrix, otherwise we need to rewrite a lot of tests, or else maintain a separate set of scripts for the matrix.
- Majority of tests assume a primary on 27017 or a replica set on 27017/8/9 and they assume that it's up before the tests start running.
- For jenkins, you should assume that the orchestration service is coming up fresh before every test run.
- Service wouldn't be shared at all.
- Orchestration service should be just like a bridge between language(java, php) and complex logic related to process management.
- Service shouldn't know about server versions. Should be discussed.
- UI would be nice for a local dev use.

## Config

- Names of the releases that you support shouldnt be hardcoded, they should just come from the file.
- The location of the config file along with the default release to use for all instances should be given though cmd arg while starting.
- Release name should be given though cmd arg while starting.
- If no arguments passed, the location of 'mongod' should be default to $PATH.

```javascript
{
  "releases" : {
    "stable-release": "/mnt/jenkins/mongodb/stable/stable-release",
    "legacy-release": "/mnt/jenkins/mongodb/legacy/legacy-release",
    "unstable-release": "/mnt/jenkins/mongodb/unstable/unstable-release"
  },
  "last_updated": "2012-08-28 17:45:00.000000"
}
```

## Workflow

1. Start orchestration service.
2. Create initial cluster according to $mongo_server and $mongo_configuration settings.
3. Stop script just shuts down the orchestration service.

- Service should be started on known port to be used by integration tests directly as well.
- Shuting down that takes all child processes down.
- In case of failure it would be nice if service cleaned up after itself on a restart, so it would have to "remember" what servers it had started.

## Plan of adoption

1. Deploy this service on jenkins and use it for the matrix on the java driver tests.
2. Roll it out for all driver matrix builds.
3. Add shard support
4. Port the Python tests to it.

## Future
- Mixed version clusters.
- Would be nice to have on ec2 with a farm of servers available and with UI.



