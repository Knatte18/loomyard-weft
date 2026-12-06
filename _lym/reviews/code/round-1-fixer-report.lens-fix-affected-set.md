```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens over F1, F3, F4 and F5, rerunning each finding's own search for members the fix missed.

No findings.

- **F1:** every site that names a Python marker path or builds a Python `Dependency` was updated. The marker path or its Version form appears only in `dependency.go`, `uvlock.go` and the tests (farmwire, farmserve, farmlisten), and all of them use the `/cpXY` form. `farmattempt.go:690` and `dependencies.go:572` print `name@version` for the sent-dependency record, which now shows `1.0/cp312`. That is cosmetic and not a defect.
- **F3:** the sentences saying every extra is followed are now correct in `uvlock.go:271`, `farmlisten/doc.go:81` and `docs/python-hub.md:190-191`. The `uvlock_test.go:166` comment is about marker evaluation (`extra == 'dev'` holds), which is still true. `docs/gate-farm.md` and `docs/overview.md` say nothing about extras.
- **F4:** `docs/gate-farm.md:196-203` and `docs/overview.md` already carry the Python local-cause list, so only `farmdoc.go` was stale.
- **F5:** the last-use wording is consistent in `python.go:68` and `farmserve/doc.go:129`. Go and NuGet markers are untouched, since `markUsed` is implemented only for `uvLockDependencies`.

Findings left unchecked: none.

Throwaway repositories created: none.

Tool calls:
1. Grep over `.go`, `.md` and `.yaml` for marker, held-path, extra and last-use sites. My context lacked a repo-wide set search.
2. Grep for hard-coded Python `Dependency` literals in tests, plus the `uv.lock` and wheel lines in `docs/gate-farm.md` and `docs/overview.md`. My context lacked those docs and any other test literals.
3. Grep for other non-test consumers of `Dependency.Version` and `MissingDependencies`, plus `docs/gate-farm.md` lines 194-204. My context lacked those consumers and that section.
