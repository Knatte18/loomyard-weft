```yaml
lens: fix-consistency
outcome: reported
```

No findings.

I checked the change set for stale siblings and twins and found none:
- `receiveModules` has two callers, `runsession.go:92` and its test. `runsession.go:92` now gets the module cache directory from `connection.go:313`, and the `runSession.modules` comment now says so.
- `moduleDownloads` keeps its one use, in `missingModules` at `connection.go:261`, which still reads the download directory.
- `chooseTrim`, `grantHeads` and `weigh` have each been updated at every call site.
- No file, doc or test still refers to the removed `target_mb` log key.
- The `cacheItems` doc, the `doc.go` trim paragraph and the new `moduleCacheItems` doc agree with each other.

Calls made (1):
1. A grep for `target_mb`, `chooseTrim`, `grantHeads(`, `.weigh(`, `moduleDownloads` and `receiveModules` across `.go` and `.md` files. My context did not show the callers of the changed signatures or any stale reference to the renamed log key.

I created no throwaway repositories.
