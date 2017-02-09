# Timeline

1. Wednesday morning: [Pick a sha](#pick-sha)
2. Thursday: everything below.

# <a name="pick-sha"></a>Pick a sha

* Pick a sha, usually latest green master
`$ BETA_SHA="$(git rev-parse origin/master)"`

* Push to [test cluster](https://github.com/cockroachlabs/production), at least one of `beta` or `gamma`, and a race-enabled build on `rho`
* Create an issue named `beta-YYYYMMDD` where YYYYMMDD is the release date (next day). Paste in the release process template below, filling in the candidate SHA and deployment status.

```
The candidate SHA is XXX EDIT ME XXX.
Deployment status is XXX EDIT ME XXX.

[Release process checklist](https://github.com/cockroachdb/cockroach/wiki/Release-Process)
- [ ] Check and verify cluster status
- [ ] Tag release and push tag
- [ ] [Trigger release build](https://teamcity.cockroachdb.com/viewType.html?buildTypeId=Cockroach_MergeToMaster)
- [ ] Check and verify binaries
- [ ] Announce version to the registration cluster - see internal production instructions
- [ ] Update homebrew
- [ ] Update docs
- [ ] External communications for release
```


# <a name="check-cluster"></a>Check cluster status

* Look at the health of the cluster
* Document any known problems in the `beta-YYYYMMDD` issue. Specify whether they are new since the latest beta release.
* Go/nogo decision: this is very subjective. Discuss whether to proceed or not.

# <a name="tag-release"></a>Tag the release

1. Sync to the commit you want to use:

   ```bash
   $ BETA_SHA="xxxxxxxxx"
   $ git checkout ${BETA_SHA}
   ```

2. Define the tag name in `beta-YYYYMMDD` format:

   ```bash
   $ BETA_TAG="beta-$(date +"%Y%m%d")"
   ```

3. Add a git tag:

   ```
   $ git tag ${BETA_TAG}
   ```

4. Push the git tag:

   If `cockroach/cockroachdb` is your origin branch, use:

   ```
   $ git push origin ${BETA_TAG}
   ```

   If you get an unexpected prompt for your GitHub credentials when pushing the tag to `origin`, try this command to switch your git remote from `https` to `ssh`:

   ```bash
   $ git remote set-url origin git@github.com:cockroachdb/cockroach.git
   ```

   Otherwise, make sure you're pushing to upstream.

5. Verify that the tag was pushed successfully. It should be at the top of [this list](https://github.com/cockroachdb/cockroach/tags).

# <a name="trigger-build"></a>Trigger the release build

1. Go [here](https://teamcity.cockroachdb.com/viewType.html?buildTypeId=Cockroach_MergeToMaster) in teamcity.
2. In the **Active branches** drop-down, select the beta branch (the branch that matches the beta tag).
3. Click **Run** in the upper right.

# <a name="check-binaries"></a>Check the binaries

Pushing a tag matching the regexp `beta-[0-9]+` will *not* automatically trigger a build.
Go to `TeamCity -> Release Build`, then pick your beta tag from the list of active
branches. Trigger a build. This currently takes about 40 minutes.

On success, new binaries will have been pushed S3:

```bash
# Check the S3 bucket for the list of binaries.
$ aws s3 ls s3://binaries.cockroachdb.com
...
2016-06-02 13:03:44   12707379 cockroach-beta-20160602.darwin-10.9-amd64.tgz
2016-06-02 13:03:38   13146080 cockroach-beta-20160602.linux-amd64.tgz
...

# On linux: check the linux binary.
$ curl https://binaries.cockroachdb.com/cockroach-${BETA_TAG}.linux-amd64.tgz | tar xz
$ ./cockroach-${BETA_TAG}.linux-amd64/cockroach version --deps
Build Tag:   beta-20170105
Build Time:  2017/01/05 17:47:53
Platform:    linux amd64
Go Version:  go1.7.3
C Compiler:  gcc 4.9.2
Build Deps:
  github.com/cockroachdb/cockroach         e1ef4ec96659ef27ff29d923014f416070a982b6
  github.com/cockroachdb/cockroach/vendor  1e2620560b6dc0b7f97e0739e874cbe3386fe5a7

# On OSX: check the darwin binary.
$ curl https://binaries.cockroachdb.com/cockroach-${BETA_TAG}.darwin-10.9-amd64.tgz | tar xz
$ ./cockroach-${BETA_TAG}.darwin-10.9-amd64/cockroach version --deps
Build Tag:   beta-20170105
Build Time:  2017/01/05 17:52:05
Platform:    darwin amd64
Go Version:  go1.7.3
C Compiler:  4.2.1 Compatible Clang 3.8.0 (tags/RELEASE_380/final)
Build Deps:
  github.com/cockroachdb/cockroach         e1ef4ec96659ef27ff29d923014f416070a982b6
  github.com/cockroachdb/cockroach/vendor  1e2620560b6dc0b7f97e0739e874cbe3386fe5a7

# Check the docker image.
$ docker run cockroachdb/cockroach:${BETA_TAG} version --deps
Status: Downloaded newer image for cockroachdb/cockroach:beta-20170105
Build Tag:   beta-20170105
Build Time:  2017/01/05 17:47:53
Platform:    linux amd64
Go Version:  go1.7.3
C Compiler:  gcc 4.9.2
Build Deps:
  github.com/cockroachdb/cockroach         e1ef4ec96659ef27ff29d923014f416070a982b6
  github.com/cockroachdb/cockroach/vendor  1e2620560b6dc0b7f97e0739e874cbe3386fe5a7
```

# <a name="reg-cluster"></a>Announce the version to the registration cluster

Instructions for this are internal.

# <a name="update-docs"></a>Update docs and version numbers


## Brew recipe

* edit [https://github.com/cockroachdb/cockroach/blob/master/build/cockroach.rb](https://github.com/cockroachdb/cockroach/blob/master/build/cockroach.rb)
* update the `:tag` line to the new tag
* update the `:revision` line to the new sha
* send PR and merge (review not required)

## Documentation

* Update version and build:
  * Edit [https://github.com/cockroachdb/docs/blob/gh-pages/_data/strings.yml](https://github.com/cockroachdb/docs/blob/gh-pages/_data/strings.yml)
  * Update the `version: ` line with the new tag
  * Update the `build_time: ` line with the new tag and build date
  * Update the `start_time: ` line to any time after the build_time
* If a new top-level SQL statement was added, add it to the `specs` list in `github.com/cockroachdb/docs/generate/main.go`.
* Update cockroach.
* Update auto-generated SQL diagrams and functions and operators:
  * `cd github.com/cockroachdb/docs`
  * `make`
* Write release notes:
```bash
# Get the list of all merged changes between two betas:
git log --merges beta-2017####..beta-2017####
# Get the count of merges:
git log --oneline --merges beta-2017####..beta-2017#### | wc -l
# Get the list of contributors:
git log --format=%aN --no-merges beta-2017####..beta-2017#### | sort | uniq -c |sort -n
```
   * See https://github.com/cockroachdb/cockroach/compare/beta-20170126...beta-20170209 (editing the url; use the candidate SHA if the new tag hasn't been pushed yet) for a list of all new changes in the beta.
   * Add release notes as a new `<build-name>.md` file in root directory
   * Add the new file to the **Release Notes** section of [https://github.com/cockroachdb/docs/blob/gh-pages/_data/sidebar_doc.yml](https://github.com/cockroachdb/docs/blob/gh-pages/_data/sidebar_doc.yml). Move the last entry in the list to [older-versions.md](https://github.com/cockroachdb/docs/blob/gh-pages/older-versions.md)
* Once merged, have Jesse re-generate docs and push to `cockroachlabs.com/docs`
* Add the version to the [registration server](https://github.com/cockroachlabs/production#publishing-a-new-release-version)

## External Communications

* Send release notes to users.
   * Create styled email in HubSpot.
   * Send styled email to "release notes" list. 
   * Send copy of styled email [less the "unsubscribe" options] to the User Group and Developers Group. 
