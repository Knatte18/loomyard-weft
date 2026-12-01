```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

I reran each set search over `internal/farmserve`, in one grep.

- **F1:** `receiveModules` has two callers, `runsession.go:92` and `modules_test.go`. `runsession.go:92` takes `s.modules`, which `connection.go:313` now sets to `moduleCacheDir(...)`, so it matches the new cache-root parameter. `ownPath` and `makeOwnedDirs` now have no callers outside `modules.go`. No `os.Rename`, `os.Stat` or `os.Mkdir` on a run-controlled path is left in the module install path. The one `os.Rename` found, `provision.go:470`, moves a Go distribution and is unrelated.
- **F2:** `s.root.pressure()` is called only from `scheduler.go:161`, in `measure`, which runs outside `s.mu`. `weigh` and `grantHeads` each have one caller, and both take the new `measurement` argument.
- **F3:** `chooseTrim` has two callers, `trim.go:104` and `trim_test.go:54`, and both pass bytes. The `target_mb` log key is gone from the repository.
- **F6:** `moduleCacheItems` has one non-test caller, `cacheItems`, which passes the module cache directory. The download-directory prefix is computed from that same directory.
- **Unchecked:** F5 and F9 are single-site test additions with no set premise. F11 to F13 are in `gatecli` and need no search of `farmserve`.

Calls made:
1. `grep -rnE` over `internal/farmserve` for `ownPath`, `makeOwnedDirs`, `chooseTrim(`, `.weigh(`, `grantHeads(`, `.pressure()`, `receiveModules(`, `moduleDownloads(`, `moduleCacheDir(`, `target_mb`, `os.Rename` and `.modules`. This showed callers outside the files my context holds, such as `provision.go` and `connection.go`.

I created no throwaway repositories.
