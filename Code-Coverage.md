Coverage is computed in a [nightly teamcity build](https://teamcity.cockroachdb.com/project.html?projectId=Cockroach_Coverage). This coverage ignores any automatically generated files such as protocol buffers as well as binaries that aren't necessary for running cockroach. For more info see the coverage [ignore file list](https://github.com/cockroachdb/cockroach/blob/master/build/upload-coverage.sh#L20).

You can view the coverage results at https://codecov.io/gh/cockroachdb/cockroach or https://coveralls.io/github/cockroachdb/cockroach.

Note: If a test fails no coverage is generated for that package which can lead to inconsistent coverage results from day to day.