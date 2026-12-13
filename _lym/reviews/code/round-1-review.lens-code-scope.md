```yaml
lens: code-scope
outcome: reported
```

Lens code-scope: tracing each change in the diff to the board entry's Goal points and each Goal point to the changes that build it.

**Decisions**
The record has no `Added after Discussion` entries, so the decisions are the Goal points alone:

- **G1 (Aim):** lym runs every host git child in a worktree with a tented start only while tenter has frozen that start after a clean check, then thaws it. This includes the pusher and the gate's fingerprint.
- **G2 (pin):** bump `go.mod` to 8d88a7b, a later tenter main commit, or v0.4.0 if cut.
- **G3 (condition):** the freeze has a hard timeout; on timeout tenter thaws and lym's git does not run.
- **G4 (condition):** tenter refuses while a process of the start holds a git lock.

**Per change → decision**

- **C1** `go.mod`/`go.sum` move to tenter v0.3.1-0.20261213122609-6fcfd55c1e04 → G2. The pseudo-version builds on v0.3.0, so the pin did not skip a v0.4.0 tag.
- **C2** `internal/tenting/agentpolicy/grants.yaml` comment edits (devpts) → forced by C1. They match tenter's `cli/testdata/lym-agent/grants.yaml` at the pin; the diff leaves only the known header and `CLAUDE_CONFIG_DIR` lines different.
- **C3** `internal/gitexec/freeze.go` and the `runAttempt` changes in `gitexec.go` (`gitCommandLine`, `*FreezeRefusedError` on exit 125) → G1. G3 and G4 are reached through tenter's verb: `holdTimeout`, `lockFileRefusal`, and the 125 status making no git run.
- **C4** `export_test.go` (`SetLymBinaryForTest`), the `testmain_test.go` tenter dispatch and `freeze_linux_test.go` → forced by C3.
- **C5** the `gitexec/doc.go` "Tented starts" section, the `PATTERN.md` line and the `pattern/PATTERN-gitrepo-client-boundary.md` rule and notes → forced by C3, since the rule documents would otherwise be stale.
- **C6** commit f70f5e7, which shortens the `PATTERN.md` entry → forced by C5 and the length cap.

No change lacks a trace.

**Per decision → changes**

- **G1:** C3, with C4 and C5. The pusher (gitrepo push through gitexec) and the gate fingerprint (`internal/gatecli/green.go:473`, `gitexec.Run`) are covered. The two gaps are findings 1 and 2 below.
- **G2:** C1, and C2 follows from it.
- **G3:** C3, through the verb's 125 refusal: `freeze_linux.go` `requestHold` and the watcher's `notInTime` refusal in `hold_linux.go`.
- **G4:** C3, through the watcher's `lockFileRefusal` (`hold_linux.go`).

**Findings**

1. **MEDIUM — scope** — `internal/gitexec/doc.go` (Tented starts, "Bound: a git spawned outside this package, such as quarry's delta read, runs unfrozen"). The diff leaves a host git child in a task worktree unfrozen, which the Aim does not license:
   - `planglyph.Delta` reaches it from `failuretrace/trace.go:365` (`internal/planglyph/delta.go:33-49`, `repo.DeltaGit`).
   - quarry runs its own `exec.Command("git", ...)` diff with no hooks path and no program-running overrides. A diff's external diff or textconv key planted after the start's check therefore runs outside the tent with no freeze.
   - The Aim asks for "every host git child in a worktree with a tented start". The summary and doc state this as a bound, but no `Added after Discussion` entry or ruling accepts it.
   - Fix: route that delta read through gitexec, or through the freeze verb. Otherwise the parent must rule the bound in.
2. **LOW — scope** — `internal/gitexec/repoconfig.go:205`, `internal/gitexec/gitexec.go:216`, `internal/gitexec/hostgate.go:103`. The config listing, the `--version` probe and `remote get-url` still spawn git directly, unfrozen, in the call's directory. The Aim names no exception.
   - Each runs no repository program. A key planted after the listing is still met by the frozen run's check, so the risk is low.
   - The exception is still unrequested against "every host git child", and it is recorded only in the writer's own summary and doc.
   - Fix: wrap them too, or have the parent record the exception.

Tool calls:
1. Read `internal/planglyph/delta.go` and grepped its callers, because the context did not show how quarry's delta spawns git or who calls it.
2. Grepped the gate fingerprint's git path in `internal/gatecli/green.go`, because the context did not show whether the fingerprint the Aim names goes through gitexec.

I created no throwaway repositories.
