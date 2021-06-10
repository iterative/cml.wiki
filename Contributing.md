# Guidelines

## Contributions

PR tests won't all pass due to missing credentials. Don't worry - we're [working on it](https://github.com/iterative/cml/issues/183)!

## Maintainers: New PR

1. Use a branch and PR targeting `master`
1. After at least 1 approving review, RM will merge

## Maintainers: New Release

1. `git checkout master && git pull && npm version vM.m.p && git push && git push --tags`
1. Draft a new [release](https://github.com/iterative/cml/releases)
   - make sure all commits since last release are summarised in the release notes