# Guidelines

## Contributions

Pull request tests won't run until maintainers approve them.

## Coding conventions

As per @DavidGOrtega, all the CML JavaScript code should follow the [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript) (?)

## Maintenance
### New pull requests

1. Use a branch and create a pull request targeting the `master` branch
1. Release managers will be in charge of merging pull requests after a one or more approving review.

## New releases

1. `git checkout master && git pull && npm version vM.m.p && git push && git push --tags`
1. Draft a new [release](https://github.com/iterative/cml/releases)
   - make sure all commits since last release are summarised in the release notes