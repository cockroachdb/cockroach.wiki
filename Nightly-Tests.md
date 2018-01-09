## Overview

Every night, a set of tests run as part of the TeamCity project [Nightlies](https://teamcity.cockroachdb.com/project.html?projectId=Cockroach_Nightlies&tab=projectOverview). These tests have a few common characteristics:

* They set up a temporary CockroachDB cluster and run load against it.
* Their runtime is too long for them to be included in CI.

All nightly tests, except for [Jepsen](https://teamcity.cockroachdb.com/viewType.html?buildTypeId=Cockroach_Nightlies_Jepsen), use [Terraform](https://www.terraform.io/) to create and destroy their temporary cluster. It may be wise to remove Terraform in the future, given the cognitive overhead of using a tool that provides much more functionality than we need.

## Test Entry Points

TeamCity jobs execute various bash scripts that, in turn, run the relevant tests. These files are named `teamcity/build-*.sh`. Key files include:

(to finish)

## Key Source Files

* [pkg/acceptance/terrafarm](https://github.com/cockroachdb/cockroach/tree/master/pkg/acceptance/terrafarm) - `terrafarm.(*Farmer)` is our thin wrapper around Terraform. It's used by most nightlies to setup, interact with, and destroy the temporary cluster for the test.
* [pkg/acceptance/terraform](https://github.com/cockroachdb/cockroach/tree/master/pkg/acceptance/terraform) - Contains the Terraform config files. Reference: [Terraform configuration docs](https://www.terraform.io/docs/configuration/index.html).
* [pkg/acceptance/allocator_test.go](https://github.com/cockroachdb/cockroach/blob/master/pkg/acceptance/allocator_test.go) - Allocator tests, including the [schema change test](https://teamcity.cockroachdb.com/viewType.html?buildTypeId=Cockroach_Nightlies_SchemaChangeTest3to510g) and [test steady 6 nodes](https://teamcity.cockroachdb.com/viewType.html?buildTypeId=Cockroach_Nightlies_Steady_6Medium).
* [pkg/acceptance/continuous_load_test.go](https://github.com/cockroachdb/cockroach/blob/master/pkg/acceptance/continuous_load_test.go) - Continuous load tests.
