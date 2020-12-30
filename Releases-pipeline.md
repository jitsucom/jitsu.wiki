## Introduction

This page describes **EventNative** repository branches and releases pipeline.

## Dictionary
We think in terms of features and hotfixes.
- **feature** is a new functionality piece to add (for example, add supporting of a new type of destination). New feature branches are created from **beta**.
- **hotfix** is a changing piece. It is usually used for fixing bugs as well as little fast changes. New hotfix branches are created from **master**.

## Branches

**EventNative** repository has two protected branches - **master** and **beta**. 
- **master** is the latest stable version. This branch is a source for the Docker `latest`, versioned tags, and for all hotfixes.
- **beta** is a development branch. This branch is a source for the Docker `beta`, beta versioned tags (XX.YY-betaN), and for all features.

## Pipeline

Features and hotfixes have different life-cycle pipelines.
### Features
Once a feature branch has been created from **beta** and the feature implementation is pushed then the branch is merged into **beta** with GitHub Pull Request. CicleCI builds a docker image with version: `beta` on every commit to **beta** branch (read more about our [CircleCI pipeline](https://github.com/jitsucom/eventnative/wiki/CircleCI-and-Docker-Releases#on-every-beta-push-circleci-runs)). **beta** branch accumulates implemented features and once a week or two weeks we do [releases](#Releases).

### Hotfixes
Once a hotfix branch has been created from **master** and the hotfix implementation is pushed then the branch is merged into **master** with GitHub Pull Request. CicleCI builds a docker image with version: `latest` on every commit to **master** branch (read more about our [CircleCI pipeline](https://github.com/jitsucom/eventnative/wiki/CircleCI-and-Docker-Releases#on-every-beta-push-circleci-runs)). Then a [new release is created](#Releases).


## Releases
Production releases are created from **master** with [semver](https://semver.org/) periodically or on every hotfix.
Beta releases are created from **beta** with versions: `XX.YY-betaN` where XX - a major version, YY - a next minor version (incremented latest minor version from master), N - patch version.