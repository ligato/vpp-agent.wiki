# Versioning (Tags)

All new releases are preferably tagged by using [semantic versioning](https://semver.org/) format. 
* Always use full format: `MAJOR.MINOR.PATCH` (e.g. **v2.0.0**)

# Development

All new development is merged into development branch (`dev`). The development branch should be tagged with an _alpha_ version of next release.

# Releases

## New Release

New releases increase major or minor number for the release version. 

Release process consists of following steps:
1. create new release branch `release/<MAJOR>.<MINOR>.x` based on `dev` branch (e.g. release `2.3.0` would have `release/2.3.x`)
2. update `CHANGELOG.md` with changes since _alpha_ (e.g. release `2.3.0` would list changes since tag `v2.3.0-alpha`)
3. create new _beta_ tag representing pre-release version (e.g. `v2.3.0-beta`)
4. add/cherry-pick only fixes to the release branch
5. when release is ready, switch to `master` branch and merge the release branch into `master`
6. create new annotated _release_ tag for the final release version (e.g. `v2.3.0`, do not omit last zero!)
7. merge the release branch into the `dev` branch

When the **master** branch is ready, it is tagged using annotated tag in this format: 
- tag name: `v2.0.0`
- message: `Release 2.0.0`

Git command: 
```sh
git tag -m 'Release 2.0.0' v2.0.0`
```

Then the tag is pushed to the upstream repository (`git push --tags upstream`). After the tag is pushed to the upstream, new GitHub release is created, using this format:
- release title: `Release 2.0.0`
- description: `See [Release notes](https://github.com/ligato/vpp-agent/blob/master/CHANGELOG.md#v2.0.0)`

## Patch Releases

For patch releases, new release branch is created (if doesn't exist yet) based on the last release from same minor version. The release branch has name in following format: `release/2.0.x`.

Then all the necessary fixes are cherry-picked to this release branch, after that the `CHANGELOG.md` file is updated with relevant information and new tag is created for the respective patch version. After that the release branch can be merged into `dev` branch (used to sync CHANGELOG).