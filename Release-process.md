# Tagging a release

1. Sync to the commit you want to use
2. Determine the tag name: `beta-YYYYMMDD`
3. Add and push a git tag: `git tag beta-YYYYMMDD && git push origin beta-YYYYMMDD`

```bash
$ BETA_SHA="xxxxxxxxx"
$ git checkout ${BETA_SHA}
$ BETA_TAG="beta-$(date +"%Y%m%d")"
$ git tag ${BETA_TAG}
$ git push origin ${BETA_TAG}
```

# Checking the build

Pushing a tag matching the regexp `beta-[0-9]+` will trigger a circle-ci build.

Check its [status](https://circleci.com/gh/cockroachdb/cockroach/). This currently takes about 40 minutes.

If built successfully, new binaries will be pushed S3.
* check the S3 bucket: `s3://binaries.cockroachdb.com/`
* check the linux URL: `https://binaries.cockroachdb.com/cockroach-beta-YYYYMMDD.linux-amd64.tgz`
* check the OSX URL: `https://binaries.cockroachdb.com/cockroach-beta-YYYYMMDD.darwin-10.9-amd64.tgz`
* download each binary on its corresponding OS, extract, and verify the build tag listed by `cockroach version`
* try to pull the docker image: `docker pull cockroachdb/cockroach:beta-YYYYMMDD`. test it with `docker run cockroachdb/cockroach:beta-YYYYMMDD version`

```
$ aws s3 ls s3://binaries.cockroachdb.com
...
2016-06-02 13:03:44   12707379 cockroach-beta-20160602.darwin-10.9-amd64.tgz
2016-06-02 13:03:38   13146080 cockroach-beta-20160602.linux-amd64.tgz
...

# On linux:
$ curl https://binaries.cockroachdb.com/cockroach-${BETA_TAG}.linux-amd64.tgz | tar xz
$ ./cockroach-${BETA_TAG}.linux-amd64/cockroach version
Build Tag:   beta-20160602
Build Time:  2016/06/02 16:44:43
Platform:    linux amd64
Go Version:  go1.6.2
C Compiler:  gcc 4.9.2

# On OSX:
$ curl https://binaries.cockroachdb.com/cockroach-${BETA_TAG}.darwin-10.9-amd64.tgz | tar xz
$ ./cockroach-${BETA_TAG}.darwin-10.9-amd64/cockroach version
Build Tag:   beta-20160602
Build Time:  2016/06/02 16:44:43
Platform:    Darwin-10.9 amd64
Go Version:  go1.6.2
C Compiler:  gcc 4.9.2
```

# Update docs and version numbers

## Documentation

* Update version and build:
  * Edit [https://github.com/cockroachdb/docs/blob/gh-pages/_data/strings.yml](https://github.com/cockroachdb/docs/blob/gh-pages/_data/strings.yml)
  * Update the `version: ` line with the new tag
  * Update the `build: ` line with the new tag and build date
* If a new top-level SQL statement was added, add it to the `specs` list in `github.com/cockroachdb/docs/generate/main.go`.
* Update auto-generated SQL diagrams and functions and operators:
  * `cd github.com/cockroachdb/docs`
  * `make`
* Write release notes:
   * Add release notes as a new `<build-name>.md` file in root directory
   * Add the new file to the **Release Notes** section of [https://github.com/cockroachdb/docs/blob/gh-pages/_data/sidebar_doc.yml](https://github.com/cockroachdb/docs/blob/gh-pages/_data/sidebar_doc.yml)  
* Once merged, have Jesse re-generate docs and push to `cockroachlabs.com/docs`
* Add the version to the [registration server](https://github.com/cockroachlabs/production#publishing-a-new-release-version)

## Brew recipe

* edit [https://github.com/cockroachdb/cockroach/blob/master/build/cockroach.rb](https://github.com/cockroachdb/cockroach/blob/master/build/cockroach.rb)
* update the `:tag` line to the new tag
* update the `:revision` line to the new sha
* send for review and merge

## External Communications

* Send release notes to users.
   * Create styled email in HubSpot.
   * Send styled email to "release notes" list. 
   * Send copy of styled email [less the "unsubscribe" options] to the User Group and Developers Group. 
