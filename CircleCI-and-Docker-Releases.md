**EventNative** CircleCI integration has following pipelines:

## On every branch push CircleCI runs

- Backend tests

## On every **master** push CircleCI runs
- Backend tests
- Building Docker image
- Pushing Docker image:latest to [DockerHub](https://hub.docker.com/repository/docker/ksense/eventnative)

## On every **beta** push CircleCI runs
- Backend tests
- Building Docker image
- Pushing Docker image:beta to [DockerHub](https://hub.docker.com/repository/docker/ksense/eventnative)

## On every git tag push CircleCI runs
- Backend tests
- Building Docker image
- Pushing Docker image:tag to [DockerHub](https://hub.docker.com/repository/docker/ksense/eventnative)

## Notes
- We have to name tags with "v" prefix e.g. v1.0.0 or v0.1.10. In docker hub tag will be pushed without "v" prefix.
- If you push some changes and don't want to initiate any pipelines just add "[ci skip]" or "[skip ci]" to your commit message 
e.g. git commit -m "changed readme.md [ci skip]" 