All CML commands are supported on all backends. Exceptions are listed below.

Feature | GitHub | GitLab | BitBucket`*`
------- | ------ | ------ | ------------
`cml publish --native` | :x: [cli#1895](https://github.com/cli/cli/issues/1895) [[workaround](https://github.com/iterative/minroud-s3)] | :heavy_check_mark: | :heavy_check_mark:
`cml comment update` | :heavy_check_mark: | :x: [gitlab#333000](https://gitlab.com/gitlab-org/gitlab/-/issues/333000) | :heavy_check_mark:
`cml check create` | :heavy_check_mark: | :hourglass: [cml#824](https://github.com/iterative/cml/issues/824) | :x:
`cml pr create {--merge,--rebase,--squash}` | :heavy_check_mark: | :heavy_check_mark: | ⚠️ [BCLOUD-14286](https://jira.atlassian.com/browse/BCLOUD-14286)
`cml runner launch --reuse-idle` | :heavy_check_mark: | :heavy_check_mark: | :x:
`cml runner launch --docker-volumes` | :x: | :heavy_check_mark: | :x:
[`setup-cml`](https://github.com/iterative/setup-cml) | :heavy_check_mark: | :x: | :x:

`*` Bitbucket Cloud is supported, but not Bitbucket Data Center (formerly Bitbucket Server) [cml#140](https://github.com/iterative/cml/issues/140)

Feature | AWS | Azure | GCP
------- | --- | ----- | ---
`cml runner launch --cloud-permission-set` | :heavy_check_mark: | :x: | :heavy_check_mark: