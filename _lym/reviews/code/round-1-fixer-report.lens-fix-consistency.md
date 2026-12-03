```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix round's change set for stale siblings and twins (lens fix-consistency).

**Findings**

1. **LOW** — `docs/gate-farm.md:140`
   - Changed text: the F11 routing change in `farmRoute`, which now keeps a vstest tier with more than one invocation local, along with its updates to the `farmRoute` doc comment and `internal/gatecli/doc.go:504`.
   - Summary: the operator's farm guide says only that a vstest tier asking for a TRX results file stays on the hub's machine. It leaves out the new case of a vstest tier with two or more invocations.
   - Evidence: the guide line reads "A vstest tier that asks for a TRX results file stays on the hub's machine too." The two code-side docs now name the second condition.

2. **LOW** — `_lym/landing/summary.md`, "Gate" bullet (`**Gate (internal/gatecli).**`)
   - Changed text: the same F11 change.
   - Summary: the bullet says "A `vstest` tier may now go to the farm when it asks for no TRX results file." That is now incomplete, since the tier must also run at most one invocation.
   - Evidence: `farmRoute` now carries `&& len(run.invocations) <= 1`.

3. **LOW** — `_lym/landing/summary.md`, "Hub side" bullet; also `internal/farmlisten/doc.go:19` and `:54-58`
   - Changed text: F2 (`CallerToolchain` now takes a directory, and the farm listener refuses a run whose toolchain version differs from the one it provisioned) and F3 (`WorktreeDependencies` returns an error for a .NET project with no current restore).
   - Summary: the package doc and the summary were not updated for either behaviour.
   - Evidence: the Provisioning section of `farmlisten/doc.go` says "CallerToolchain reads that toolchain" and is silent on the per-worktree directory (`global.json`). It is also silent on the refusal when a run names another version.
   - Evidence: the Runs section describes only the lock and assets files, and omits that a project with neither a lock file nor a current assets file makes the read fail.
   - Evidence: the summary's "Hub side" bullet and its "Design decisions" bullet on `dotnet restore` give no hint of either behaviour.

4. **LOW** — `internal/gatecli/doc.go` (my wording check on the F16 edit; no evidence of a defect)
   - Changed text: the farm-run paragraph the fixer rewrote.
   - Summary: the new text covers the restore check, but the farm-attempt paragraph does not mention the new fallback "this machine's toolchain for the worktree is unknown". That fallback is a new way a run goes local before it starts.
   - Evidence: the existing sentence "Any failure before the run starts prints one line naming the cause and runs the tier on local slots" covers it generically, so this is not a stale statement.

**Tool calls**

- `grep` over `docs/gate-farm.md`, `docs/overview.md`, `internal/farmlisten/doc.go`, `internal/farmwire/doc.go` and `PATTERN.md`: to find sibling docs naming the changed behaviours, which my context lacked.
- `sed` of `farmlisten/doc.go` lines 12–24 and 50–58, and `docs/gate-farm.md` lines 134–144: to read the surrounding text of the grep hits.

No throwaway repositories were created.
