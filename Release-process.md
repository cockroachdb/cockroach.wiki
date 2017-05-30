# Introduction

This document covers the release process. We distinguish between two types of releases:
* **testing**:
  * alpha/beta/release-candidate releases
  * frequent releases, small to medium testing durations
  * release notes under [testing](https://www.cockroachlabs.com/docs/releases.html#testing-releases)
  * not recommended for production use
* **production**:
  * major/minor/patch releases
  * rare releases, long testing durations
  * release nodes under [production](https://www.cockroachlabs.com/docs/releases.html#production-releases)
  * accompanying versioned documentation
  * recommended for production use

# <a name="naming-scheme"></a>Naming scheme: from development branch to stable release

We follow the [semver](http://semver.org/) versioning scheme.

Version naming and relation to branches is as follows: example for a 1.1 release.

* `1.1-alpha.20170601`:
  * type: **testing**
  * branch: `master`
  * the `YYYYMMDD` string is the release date
* `1.1-beta.20170901`:
  * type: **testing**
  * branch: `release-1.1`. Branch is cut for the first `beta` release
  * the `YYYYMMDD` string is the release date
* `1.1-rc.1`:
  * type: **testing**
  * branch: `release-1.1`
* `1.1.0`:
  * type: **production**
  * branch: `release-1.1`


# Release tracking

When starting the process for a new release, you should file an issue to track progress.

Title: `release: <release string>`. eg: `release: 1.1.2`
Copy the following todo list into the issue:

```
Candidate SHA: XXX EDIT ME XXX.
Deployment status: XXX EDIT ME XXX.

[Release process checklist](https://github.com/cockroachdb/cockroach/wiki/Release-Process)
- [ ] [Pick a sha](https://github.com/cockroachdb/cockroach/wiki/Release-Process#pick-sha), fill in `Candidate SHA` above.
- [ ] Deploy to test clusters, fill in `Deployment status` above.
- [ ] Check and verify cluster status
- [ ] [Tag release](https://github.com/cockroachdb/cockroach/wiki/Release-Process#tag-release)
- [ ] [Trigger release build](https://teamcity.cockroachdb.com/viewType.html?buildTypeId=Cockroach_MergeToMaster)
- [ ] Check and verify binaries
- [ ] Update the [Homebrew tap](/cockroachdb/homebrew-cockroach)
- [ ] Update the image tag in our Kubernetes configurations
- [ ] Update docs
- [ ] Announce version to the registration cluster (see internal production instructions)
- [ ] External communications for release
```

# <a name="pick-sha"></a>Picking a sha

## From the `master` branch: `alpha` releases only

Alpha releases are built directly from the `master` branch.

## From a release branch

Non-alpha releases are built from a release branch named `release-<major>.<minor>`. eg: `release-1.1`.

To get your changes into a release branch, do the following: example for a `1.1.2` version.
1. get your change reviewed and merged into `master` as usual
1. apply a version label (eg: `1.1.2`) to your merged pull request
1. checkout the release branch: `github checkout release-1.1`
1. create a branch for your cherry-pick: `github checkout -b <username>/cherrypick_<pr number>`
1. cherry-pick the commits from the PR: `github cherry-pick <commit sha>`
1. send a pull-request for your cherry-picked changes
    1. prepend `cherrypick:` to the title
    1. ask the reviewers of the original `master` pull request to review the cherry-pick
    1. CC `@cockroachdb/release` and mention the reason for inclusion
1. once your pull-request is merged, apply a `<version>-merged` label to the original (eg: `1.1.2-merged`)


# <a name="tag-release"></a>Tagging a release


* Push to [test cluster](https://github.com/cockroachlabs/production), at least one of `omega` or `adriatic`, and a race-enabled build on `cerulean`
* Create an issue named `Release: <version>` where version if the version string (see TAG further down). Paste in the release process template below, filling in the candidate SHA and deployment status.

```
The candidate SHA is XXX EDIT ME XXX.
Deployment status is XXX EDIT ME XXX.

[Release process checklist](https://github.com/cockroachdb/cockroach/wiki/Release-Process)
- [ ] Check and verify cluster status
- [ ] Tag release and push tag
- [ ] [Trigger release build](https://teamcity.cockroachdb.com/viewType.html?buildTypeId=Cockroach_MergeToMaster)
- [ ] Check and verify binaries
- [ ] Update the [Homebrew tap](/cockroachdb/homebrew-cockroach)
- [ ] Update the image tag in our Kubernetes configurations
- [ ] Update docs
- [ ] Announce version to the registration cluster (see internal production instructions)
- [ ] External communications for release
```


# <a name="check-cluster"></a>Check cluster status

* Look at the health of the cluster
* Document any known problems in the `Release: <version>` issue. 
* Go/nogo decision: this is very subjective. Discuss whether to proceed or not.

# <a name="tag-release"></a>Tag the release

1. Sync to the commit you want to use:

   ```bash
   $ SHA="xxxxxxxxx"
   $ git checkout ${SHA}
   ```

2. Define the tag name in `beta-YYYYMMDD` format, or `<major>.<minor>[-<modifiers]`. eg:

   ```bash
   # Beta tags contain the date.
   $ TAG="beta-$(date +"%Y%m%d")"
   # Stable tags contain the version.
   $ TAG="v1.0-rc.2"
   ```

3. Add a git tag:

   ```
   $ git tag ${TAG}
   ```

4. Push the git tag:

   If `cockroach/cockroachdb` is your origin branch, use:

   ```
   $ git push origin ${TAG}
   ```

   If you get an unexpected prompt for your GitHub credentials when pushing the tag to `origin`, try this command to switch your git remote from `https` to `ssh`:

   ```bash
   $ git remote set-url origin git@github.com:cockroachdb/cockroach.git
   ```

   Otherwise, make sure you're pushing to upstream.

5. Verify that the tag was pushed successfully. It should be at the top of [this list](https://github.com/cockroachdb/cockroach/tags).

# <a name="trigger-build"></a>Trigger the release build and check the binaries

Pushing a tag matching does **not** automatically trigger a build. We'll trigger a build that will publish the new binaries to the well-known locations that our Download links point to.

First, you should test that the release binaries are properly built:
1. Go [here](https://teamcity.cockroachdb.com/viewType.html?buildTypeId=Cockroach_TestPublishReleases) in teamcity.
2. In the **Active branches** drop-down, select the branch that matches the tag.
3. Click **Run** in the upper right.

After verifying the binaries in `s3://binaries-test.cockroachdb.com`, you can now trigger the real release build:
1. Go [here](https://teamcity.cockroachdb.com/viewType.html?buildTypeId=Cockroach_ReleaseBuild) in teamcity.
2. In the **Active branches** drop-down, select the branch that matches the tag.
3. Click **Run** in the upper right.

On success, new binaries will have been pushed S3. See them in the [WEB UI](https://console.aws.amazon.com/s3/buckets/binaries.cockroachdb.com/?region=us-west-2&tab=overview) or:

```bash
# Check the S3 bucket for the list of binaries.
$ aws s3 ls s3://binaries.cockroachdb.com
...
2016-06-02 13:03:44   12707379 cockroach-beta-20160602.darwin-10.9-amd64.tgz
2016-06-02 13:03:38   13146080 cockroach-beta-20160602.linux-amd64.tgz
...

# On linux: check the linux binary.
$ curl https://binaries.cockroachdb.com/cockroach-${TAG}.linux-amd64.tgz | tar xz
$ ./cockroach-${TAG}.linux-amd64/cockroach version
Build Tag:    beta-20170209
Build Time:   2017/02/09 16:11:47
Distribution: CCL
Platform:     linux amd64
Go Version:   go1.7.5
C Compiler:   gcc 4.9.3
Build SHA-1:  3271ce4097dcb2d7ad74b877b011dd6ee62f04d5
Build Type:   release

# On OSX: check the darwin binary.
$ curl https://binaries.cockroachdb.com/cockroach-${TAG}.darwin-10.9-amd64.tgz | tar xz
$ ./cockroach-${TAG}.darwin-10.9-amd64/cockroach version
Build Tag:    beta-20170209
Build Time:   2017/02/09 16:15:10
Distribution: CCL
Platform:     darwin amd64
Go Version:   go1.7.4
C Compiler:   4.2.1 Compatible Clang 3.8.0 (tags/RELEASE_380/final)
Build SHA-1:  3271ce4097dcb2d7ad74b877b011dd6ee62f04d5
Build Type:   release

# Check the Windows binary.
$ curl https://binaries.cockroachdb.com/cockroach-${TAG}.windows-6.2-amd64.tgz | tar xz
$ file cockroach-${TAG}.windows-6.2-amd64/cockroach.exe
cockroach-${TAG}.windows-6.2-amd64/cockroach.exe: PE32+ executable (console) x86-64 (stripped to external PDB), for MS Windows

# Check the docker image.
$ docker run cockroachdb/cockroach:${TAG} version
Status: Downloaded newer image for cockroachdb/cockroach:beta-20170209
Build Tag:    beta-20170209
Build Time:   2017/02/09 16:11:47
Distribution: CCL
Platform:     linux amd64
Go Version:   go1.7.5
C Compiler:   gcc 4.9.3
Build SHA-1:  3271ce4097dcb2d7ad74b877b011dd6ee62f04d5
Build Type:   release
```

On macOS, `scripts/verify-release-binaries.sh` will perform the above steps automatically. (On Linux, the script will be unable to verify the macOS binaries.) You'll need the [AWS CLI installed](https://aws.amazon.com/cli/).

# <a name="reg-cluster"></a>Announce the version to the registration cluster

Instructions for this are internal.

# <a name="update-docs"></a>Update docs and version numbers


## Brew recipe

If you have Homebrew, just run:

```shell
$ brew bump-formula-pr --url=https://binaries.cockroachdb.com/cockroach-${TAG}.src.tgz --version=${TAG#v} cockroach 
```

Otherwise, something like the following should do the trick:

* Check out the Homebrew formula repository and make a branch.

  ```
  $ git clone https://github.com/homebrew/homebrew-core.git
  $ git checkout -b cockroach-${TAG#v}
  ```
* Open [Formula/cockroach.rb](https://github.com/homebrew/homebrew-core/blob/master/Formula/cockroach.rb).

* Update the `url` and `version` lines with the new version. You'll need to update the `sha256` line with the SHA-256 hash of the source archive. Something like the following should do the trick:

   ```
  curl https://binaries.cockroachdb.com/cockroach-${TAG}.src.tgz | shasum -a 256
  ```
* Send PR.

Homebrew's CI will automatically build the `cockroach` binary and run a [basic test](https://github.com/Homebrew/homebrew-core/blob/14682b9a9fccaf74f9bd913f80a36ec831fcdc01/Formula/cockroach.rb#L69-L83). Circle back in about ten minutes. If Homebrew's CI is happy, that's it! You're done.

## Kubernetes configurations

Update the Docker image tag version in our various Kubernetes config files, or bug @a-robinson to do so. Currently that includes these files:

* https://github.com/cockroachdb/cockroach/blob/master/cloud/kubernetes/cockroachdb-statefulset.yaml
* https://github.com/kubernetes/kubernetes/blob/master/examples/cockroachdb/cockroachdb-statefulset.yaml
* https://github.com/kubernetes/kubernetes/blob/master/test/e2e/testing-manifests/statefulset/cockroachdb/statefulset.yaml
* https://github.com/kubernetes/charts/blob/master/stable/cockroachdb/templates/cockroachdb-petset.yaml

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