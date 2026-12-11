```yaml
lens: fix-proposal
outcome: reported
```

Task: stress-test the F1 and F4 proposals the fixer carried out. Two findings, both on F1; none on F4.

**1. MEDIUM: the new refusal in `internal/tenting/tenting.go` `forAgent` (`recordsRoot == "" && declared[name]`)**

- **Summary:** `lym claude run` from the hub's `_bolt` checkout or from a `<task>-weft` sibling now fails when tenting is on and the policy declares a records placeholder, and the way forward it names cannot be carried out.
- **Case:**
  - `internal/claudecli/machine.go:232` passes `workingLocation()`, which is a bare `lymcwd.Resolve(cwd)` (`internal/claudecli/cli.go:95-105`) with no warp-worktree check.
  - From `_bolt`, `fabricengine.RecordsWorktree` names `_bolt-weft`; from a weft sibling it names `<task>-weft-weft`. Neither exists, so `Dirs.Records` is empty.
  - The start is then refused with "restore the records worktree beside it". No such worktree ever existed or should be created.
- **Before the fix:** the same start got that checkout's anchor as `records` and went ahead.
- **Limit of the evidence:** I read this from the code and did not run it. I did not check that `lymcwd.Resolve` succeeds from `_bolt`.
- **Possible change:** keep the refusal, but word the way forward so it also covers "start from a code worktree of the hub".

**2. MEDIUM: `_lym/landing/summary.md` lines 12, 37 and 55, left unchanged by the F1 fix**

- **Summary:** the change description still says the code does what F1 removed.
- **Evidence:**
  - Line 12: "`records`: the records worktree, whose root holds the worktree's anchor;"
  - Line 37: "`records` is the records worktree, the anchor's checkout, not Bolt."
  - Line 55: "`TestRunner_StartsSessionsInTenter` pins the `records` value a hub runner passes, its anchor."
- Line 55 is now false: the test pins `Config.RecordsDir`, a separate checkout. The description also omits the new refusal for a missing records worktree.
- Any edit there needs `lym loom validate-description` afterwards.

No throwaway repositories created.

Tool calls:
- grep of the code-run callers, `coderun.go` and `machine.go`: my context did not show which locations reach `CodeRunConfiner` or the operator launch.
- grep of `_bolt/_tenter` and `_lym/landing/summary.md`: neither had been read; the policy grep matched nothing.
- `workingLocation`, `runOperatorSession` and the harden deploy site: my context did not show how the operator launch resolves its location.
