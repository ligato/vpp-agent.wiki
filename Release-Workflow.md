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

Example command: `git tag -m 'Release v2.0.0` v2.0.0`

Then the tag is pushed to the upstream repository (`git push --tags upstream`). After the tag is pushed to the upstream, new GitHub release is created, using this format:
- release title: `Version 2.0.0`
- description: `See [Release notes](https://github.com/ligato/vpp-agent/blob/master/CHANGELOG.md#v2.0.0)`