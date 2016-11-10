Paste the following template into the description of your newly created beta release issue.
```
[Release process checklist](https://github.com/cockroachdb/cockroach/wiki/Release-Process)
- [ ] Check and verify cluster status
- [ ] Tag release and push tag
- [ ] [Trigger release build](https://teamcity.cockroachdb.com/viewType.html?buildTypeId=Cockroach_MergeToMaster)
- [ ] Check and verify binaries
- [ ] [Announce version to the registration cluster](https://github.com/cockroachlabs/production)
- [ ] Update homebrew
```