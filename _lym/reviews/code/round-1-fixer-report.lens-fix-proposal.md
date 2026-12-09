```yaml
lens: fix-proposal
outcome: reported
```

Fix-proposal lens: I challenged each proposal the fixer applied as written.

**1. MEDIUM, F2: the read grant is bound to the file's inode, so it stops working after the first operator write.**
- Changed text: `internal/areaengine/grants.yaml`, the new `operator-instructions` grant with path `{lym_config}/heddle.json` and access `[read]`.
- The area's confinement is Landlock (`internal/areaengine/supervisor_linux.go:122`, `doc.go:33`).
- A Landlock path rule attaches to the inode that was open when the area started.
- Every operator write goes through `SaveOperator`, then `saveFile`, then `fsx.AtomicWrite`.
- `AtomicWrite` creates a temp file and calls `os.Rename` (`internal/fsx/fsx.go:57,72`), so `heddle.json` becomes a new inode.
- Case: the file exists at area start, so the grant is created. The operator then runs `lym heddle set --layer operator` from a host shell. The area's hubs can no longer read the file and get the permission warning again, until the area restarts.
- The reviewer's note covers only a file that does not exist at start. It does not cover a rewrite.
- A grant on the parent directory, `{lym_config}` read-only, would survive a rewrite, but it exposes the other files there. That is the real trade-off, and the review did not resolve it.
- I did not verify how tenter opens the rule: by inode, or by the parent directory for a file path. Rating it MEDIUM rather than BLOCKING because of that.

**2. LOW, F2: no test pins the new grant.**
- `grants_test.go:56` lists the default grant names by hand and omits `machine-record` and the new `operator-instructions`.
- The rubric does not require a test for a single key, so this is not a finding on its own. It matters only because finding 1 is a case no test would catch.

**3. LOW, F5: keeping a condition's unknown keys when only the glob changes can mis-apply them.**
- Changed text: `Store.Set`, `candidate.When.Unknown = s.Entries[index].When.Unknown`.
- A key a newer binary wrote may qualify the old glob, for example a negation or a scope on that glob.
- After a new glob, the old binary writes a condition with a qualifier the newer binary meant for the old glob.
- The proposal also makes the old and new `Condition` share one map. That is harmless today because nothing mutates the map.

**Checked, no finding:**
- F1: a trimmed object ends in `{` only when it has no known member. A known value always ends in a quote, digit, `]` or `}`, so the `bytes.HasSuffix` test is safe.
- F3, F6, F8: no breakage found.
- F7: the `lockWait` field and the `saveOutsideBolt` parameter are used consistently. The Bolt path still uses `DefaultBoltLockWait` at `verbs.go:669` and `:674`, which is the same behaviour as before.

**Calls made:**
1. `ls` and `grep` in `internal/areaengine`: to find the confinement mechanism and the grant test's pinned list, which my context lacked.
2. `grep` in `internal/fsx` and `internal/heddleengine/operator.go`: to confirm `SaveOperator` writes by temp file and rename.

I created no throwaway repositories.
