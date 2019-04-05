## Versioning (Tags)

All new releases are preferably tagged by using [semantic versioning](https://semver.org/) format. 
* Always use full format: `MAJOR.MINOR.PATCH` (e.g. **v2.0.0**)

## Regular Development

Any new development is done on **dev** branch.

## Major/Minor Releases

The **dev** branch is merged into **master**. The `CHANGELOG.md` file is update with list of all changes for particular release (following similar structure to previous releases). 

When the **master** branch is ready, it is tagged using annotated tag in this format: 
- tag name: `v2.0.0`
- message: `Release v2.0.0`

Example command: `git tag -m 'Release v2.0.0' v2.0.0`

Then the tag is pushed to the upstream repository (`git push --tags upstream`). After the tag is pushed to the upstream, new GitHub release is created, using this format:
- release title: `Version 2.0.0`
- description: `See [Release notes](https://github.com/ligato/vpp-agent/blob/master/CHANGELOG.md#v2.0.0)`

## Patch (Point) Releases

For patch releases, new release branch is created (if doesn't exist yet) based on the last release from same minor version. The release branch has name in following format: `release/v2.0` or `release/v2.0.x`.

Then all the necessary fixes are cherry-picked to this release branch, after that the `CHANGELOG.md` file is updated with relevant information and new tag is created for the respective patch version. After that the release branch can be merged into **dev** (mainly to sync CHANGELOG).