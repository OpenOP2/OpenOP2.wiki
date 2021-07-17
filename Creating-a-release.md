If you want to create a release, first make sure all your changes are merged in to the `develop` branch.

Then, do the following:
- Checkout `develop`
- Pull `develop` (if your changes are out of date)
- Checkout `master`
- Pull `master` (if your changes are out of date)
- Merge `develop` into `master`

This can be done at the command line with these commands in your OpenOP2 repository root directory:

```
git checkout develop
git pull
git checkout master
git pull
git merge develop
```

Devise a release name of the format `release-yyyyMMdd` like: release-20210717 for July 17th, 2021.

Then, make the following edit to `mods\openop2\mod.yaml`:

```
Metadata:
	Title: Outpost 2
	Version: {DEV_VERSION}
```

Change `{DEV_VERSION}` (or whatever is currently there) to your release string name like so:

```
Metadata:
	Title: Outpost 2
	Version: release-20210717
```

Stage and commit this file to your `master` branch.

Tag `master` with your release name: `release-20210717`.

```
git tag -a release-20210717 -m "release-20210717"
```

Push master (`git push`).

This will generate a release on the [releases page](https://github.com/OpenOP2/OpenOP2/releases). You can edit the release notes for this release.

The installers won't be available immediately; you will need to wait for the `Release packaging` task to complete on the [actions page](https://github.com/OpenOP2/OpenOP2/actions).