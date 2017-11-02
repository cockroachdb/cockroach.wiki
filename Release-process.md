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

* `1.1.0-alpha.20170601`:
  * type: **testing**
  * branch: `master`
  * the `YYYYMMDD` string is the release date
* `1.1.0-beta.20170901`:
  * type: **testing**
  * branch: `release-1.1.0`. Branch is cut for the first `beta` release
  * the `YYYYMMDD` string is the release date
* `1.1.0-rc.1`:
  * type: **testing**
  * branch: `release-1.1.0`
* `1.1.0`:
  * type: **production**
  * branch: `release-1.1.0`


# Release tracking

When starting the process for a new release, you should file an issue to track progress.

Title: `release: <release string>`. eg: `release: 1.1.2`
Copy the following todo list into the issue:

```
Candidate SHA: XXX EDIT ME XXX.
Deployment status: XXX EDIT ME XXX.

[Release process checklist](https://github.com/cockroachdb/cockroach/wiki/Release-Process)

Prep date: `XXX fill in date to roll out: usually Monday, a week before the release XXX`
- [ ] [Pick a sha](https://github.com/cockroachdb/cockroach/wiki/Release-Process#pick-sha), fill in `Candidate SHA` above.
- [ ] [Deploy to test clusters](https://github.com/cockroachdb/cockroach/wiki/Release-Process#deploy-to-test-clusters)
- [ ] fill in `Deployment status` above
- [ ] Connect to a node (`crl-sql adriatic 1`) and ask it to crash `select crdb_internal.force_panic('testing');` to verify that the crash report appears in sentry.io.
- Keep an eye on clusters until release date.

Release date: `XXX fill in date: usually Monday XXX`
- [ ] [Check cluster status](https://github.com/cockroachdb/cockroach/wiki/Release-Process#check-cluster)
- [ ] [Tag release](https://github.com/cockroachdb/cockroach/wiki/Release-Process#tag-release)
- [ ] [Trigger release build](https://github.com/cockroachdb/cockroach/wiki/Release-Process#trigger-build)
- [ ] [Check binaries](https://github.com/cockroachdb/cockroach/wiki/Release-Process#check-binaries)

- For stable releases only:
  - [ ] Update the [Homebrew Formula](https://github.com/Homebrew/homebrew-core/blob/master/Formula/cockroach.rb)
  - [ ] Update the image tag in our [Orchestrator configurations](https://github.com/cockroachdb/cockroach/wiki/Release-Process#orchestrator-configurations)
  - [ ] Update the version label in our [Red Hat Atomic Docker image](https://github.com/cockroachdb/cockroach/blob/master/build/deploy/rhel/Dockerfile). For major/minor releases, also update the documentation link in the [image's help file](https://github.com/cockroachdb/cockroach/blob/master/build/deploy/rhel/help.1)
  - [ ] Announce version to the [registration cluster](https://github.com/cockroachlabs/production#publishing-a-new-release-version)
  - [ ] Upgrade the registration cluster (reg runs latest stable version)

- [ ] Update docs
- [ ] External communications for release
- [ ] File issue for next release and assign to release coordinator
```

For unstable releases, you remove the `Homebrew`, `Orchestrator` and `registration cluster` steps.

# <a name="pick-sha"></a>Picking a sha

Alpha releases use commits from the `master` branch; all other releases use a branch named `release-<major>.<minor>.<patch>`. eg: `release-1.1.0`.

**IMPORTANT:** Be sure to pick a SHA that has a green ["Publish Bleeding Edge"](https://teamcity.cockroachdb.com/viewType.html?buildTypeId=Cockroach_MergeToMaster&tab=buildTypeHistoryList&branch_Cockroach=__all_branches__) build in TeamCity. Sometimes broken commits can end up on master or a release branch due to merge skew. It's also possible for a commit to pass the PR build, but not the release build--this happens whenever a commit breaks only the Windows build, for example.

# Cherry-pick procedure

All development starts on the `master` branch. In most cases, to add a commit to a patch release (or a beta/rc after a release branch has been created), you should submit a PR to `master` first and get it reviewed and merged there. After the PR is merged to master, follow these steps to cherry-pick it into the release branch.

1. checkout the release branch: `git checkout origin/release-1.1.0`
1. create a branch for your cherry-pick: `git checkout -b <username>/cherrypick_<pr number>` (the branch name doesn't matter)
1. cherry-pick the commits from the PR: `git cherry-pick <commit sha>` (if the PR contained multiple commits, do this for each one in order)
1. send a pull-request for your cherry-picked changes
    1. prepend `cherrypick-1.x:` to the title
    1. choose the appropriate `release-1.x` branch as the target for the PR
    1. assign `@cockroachdb/release` and the author or reviewer of the original `master` PR as reviewers
    1. If there were any non-trivial merge conflicts, be sure to call those out in the PR message so reviewers can pay closer attention to the diff

# Deploy to test clusters

For testing we use "portable" binaries. Portable binaries are built against a more compatible (read: older) libc that is expected to be available across more linux distributions.

These binaries are built automatically from merges to the `master/release` branch.

See here for the clusters to use: https://github.com/cockroachlabs/production/wiki
Note that we tend to use clusters for alpha and the patch releases, which means that you
may run into cluster version errors. In such a case, you simply wipe the offending cluster
after verifying that the error is expected. For instance, if a cluster previously ran the
latest alpha and you deploy a patch release, you may see nodes crash at startup with

> cockroach server exited with error: inspecting engines: engine <no-attributes>=/mnt/data1 requires at least v1.1-3, but running version is 1.1

For a rolling upgrade of a cluster normally just do 

```
COCKROACH_SHA=<blahblahblah> continuous_deployment/rolling_restart_cluster.sh adriatic
```

If that doesn't work for some reason, manually stage the binaries with

```
COCKROACH_SHA=<blahblahblah> crl-stage-binaries <clustername> all cockroach
```

and do the rolling restart by hand.


Wait for 24 hours, when all looks good, tell everyone on #release/production that you are pushing the binary to omega 

```
COCKROACH_SHA=<blahblahblah> continuous_deployment/rolling_restart_cluster.sh omega
```


# <a name="check-cluster"></a>Check cluster status

* Look at the health of the cluster
* Document any known problems in the issue. 
* Go/nogo decision: this is very subjective. Discuss whether to proceed or not.


# <a name="tag-release"></a>Tag the release

1. Sync to the SHA you want to use: `$ git checkout ${SHA}`
1. export TAG=`v<version string>`
1. Add a git tag named: `$ git tag ${TAG}`
1. Push the git tag: `$ git push origin ${TAG}`
1. Verify that the tag was pushed successfully. It should be at the top of [this list](https://github.com/cockroachdb/cockroach/tags).

If you get an unexpected prompt for your GitHub credentials when pushing the tag to `origin`, try this command to switch your git remote from `https` to `ssh`:

   ```bash
   $ git remote set-url origin git@github.com:cockroachdb/cockroach.git
   ```

Otherwise, make sure you're pushing to upstream.


# <a name="trigger-build"></a>Trigger the release build

Pushing a tag matching does **not** automatically trigger a build. We'll trigger a build that will publish the new binaries to the well-known locations that our Download links point to.

First, you should test that the release binaries are properly built:
1. Go [here](https://teamcity.cockroachdb.com/viewType.html?buildTypeId=Cockroach_TestPublishReleases) in teamcity.
2. In the **Active branches** drop-down, select the branch that matches the tag.
3. Click **Run** in the upper right.

After verifying the [binaries](https://console.aws.amazon.com/s3/buckets/binaries-test.cockroachdb.com), you can now trigger the real release build:
1. Go [here](https://teamcity.cockroachdb.com/viewType.html?buildTypeId=Cockroach_ReleaseBuild) in teamcity.
2. In the **Active branches** drop-down, select the branch that matches the tag.
3. Click **Run** in the upper right.

**Wait for the TC build to complete successfully before the next step.**

# <a name="check-binaries"></a>Check binaries

🎉🎉🎉 **EXPERIMENTAL:** Nikhil is working on a script to automatically verify the binaries. Follow the instructions at [benesch/bincheck](https://github.com/benesch/bincheck#testing-a-new-release). Tests are only run once a PR is made!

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

# Update version numbers

## Brew recipe

If you have Homebrew, just run (with `TAG` set. For example, `TAG=v1.1.1`):
```shell
$ brew upgrade cockroach 
```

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

## Orchestrator configurations

Update the Docker image tag version in our Kubernetes config files to the new version number. Currently that includes:

* https://github.com/cockroachdb/cockroach/blob/master/cloud/kubernetes/cockroachdb-statefulset.yaml#L123
* https://github.com/cockroachdb/cockroach/blob/master/cloud/kubernetes/cockroachdb-statefulset-secure.yaml#L149

Update the version label in our Red Hat Atomic Docker image:
* https://github.com/cockroachdb/cockroach/blob/master/build/deploy/rhel/Dockerfile

Send out a PR with these changes.

Update the version numbers in our Mesosphere DC/OS configuration files to the new version number. See the below PR for an example:

* https://github.com/cockroachdb/dcos-cockroachdb-service/pull/39

We also maintain configuration files outside our own repo. It's ok if these lag behind by a couple patch versions, but if you'd like to contribute to them it's welcome. Assign @a-robinson to any such reviews.

* https://github.com/kubernetes/kubernetes/blob/master/examples/cockroachdb/cockroachdb-statefulset.yaml#L123
* https://github.com/kubernetes/charts/blob/master/stable/cockroachdb/values.yaml#L8
* https://github.com/kubernetes/charts/blob/master/stable/cockroachdb/Chart.yaml.yaml#L3

## Update the registration cluster

* Once Docs has merged their PR and the URL for the version docs is visible, add the version to the [registration server](https://github.com/cockroachlabs/production#publishing-a-new-release-version).

# Update docs

For now, this is handled by the Docs team. 

## Update the docs site

1. Create a new `docs` branch.
1. In the `releases` directory, add a new `<version>.md` file for the release notes, e.g., `v1.1.3.md`. 
    * Use the content of the previous release notes file as a starting point.
    * Be sure to update the version in the `title` and `summary` front-matter fields, the h1 header, and the binary download links.
1. In [`_config.yml`](https://github.com/cockroachdb/docs/blob/master/_config.yml), edit the `release_info` section:
    * Update the `version: ` line with the new tag.
    * Update the `build_time: ` line with the new tag and build date.
    * Update the `start_time: ` line to any time after the build_time.
1. In the `_data` directory, add the release to either the **Production Releases** or **Testing Releases** section of [`releases.yml`](https://github.com/cockroachdb/docs/blob/master/_data/releases.yml). 
    * If it's a production release, be sure to move `latest: true` to the new version. 
1. If it's a production release (e.g., `v1.1.2` not `v1.2-alpha.20171026`), in the `_includes` directory, add the new release notes file to [`sidebar-releases.json`](https://github.com/cockroachdb/docs/blob/master/_includes/sidebar-releases.json). 

## Write release notes

1. In the `cockroach` issue for the new release, copy the candidate SHA.
1. Get all commits included in the new release:

    ```
    git log <tag of last release>...<candidate SHA>
    ```
    For example:

    ```
    git log v1.1.1...c726df2
    ```

    If you prefer, you can use the GitHub UI get these commits. Go to [https://github.com/cockroachdb/cockroach/compare/v1.1.1...c726df29](https://github.com/cockroachdb/cockroach/compare/v1.1.1...c726df29) and adjust the `base` and `compare` fields.
1. Identify the changes that should be mentioned in the release notes.
    * For both production and testing release, exclude:
        * refactoring changes
        * test deflaking/changes
    * For production releases, assume almost everything else is worth mentioning.
    * For testing releases, also exclude incomplete features (larger features tend to be spread across multiple PRs).
1. Add all release note-worthy changes to the relevant section of the release notes file:
    * Command-Line Interface Changes
    * SQL Language Changes
    * Web UI Changes
    * Performance Improvements
    * Bug Fixes
    * General Changes (e.g., change of required Go version)
    * Build Changes (e.g., compatibility with older CPUs)
    * Enterprise Feature Changes (e.g., change to backup/restore)
    * Backwards-Incompatible Changes

    If a commit message includes a `Release note:` summary, use that as a starting point. Otherwise, draft a summary yourself or ask the engineer who made the change to provide a summary. 
1. If there are new docs or doc changes worth calling out, add a **Doc Updates** section and summarize the changes there. 
1. If there are new or changed SQL statements, functions, or operators, regenerate the relevant docs (more guidance coming soon).
1. Open the PR and get it reviewed.
1. Once the release binaries are ready, rerun TeamCity and then merge when green.

# Send external communications

* Send release notes to users.
   * Create styled email in HubSpot.
   * Send styled email to "release notes" list. 
   * Send copy of styled email [less the "unsubscribe" options] to the User Group and Developers Group. 