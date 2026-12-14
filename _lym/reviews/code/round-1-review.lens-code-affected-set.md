```yaml
lens: code-affected-set
outcome: reported
```

Task: map everything the diff's changes force outside the lines it touches, under the code-affected-set lens.

**Per change: what reads, calls or asserts it, and whether it is covered**

1. **The `PlaceholderHubDir` constant, and `forAgent` filling `hub_dir` from `filepath.Dir(boltDir)`.**
   - Callers: `shuttleengine.AgentConfinement` (`tenter.go:107`), which is reached from `claudecli/machine.go:355` and `shuttleengine/tentaccount.go:209`, plus the test seam `ForAgentUnder` (`export_test.go`). Covered: the signature is unchanged and each caller passes `cfg.BoltDir`, which is `dirs.Board`, which is `<hub>/_bolt` (`fabriclayout/hubpaths.go:52-60`).
   - Fixture policies that declare placeholders (`shuttleengine/tenter_test.go:88,639,975`, `claudecli/machine_test.go:43`, `hostgitpolicy/grants.yaml`): none declares `hub_dir`, and a value is set only for a declared placeholder. Covered.
   - Tests: `TestForAgent` gains a row, and the new hub test asserts the value. Covered.
   - Docs: the `ForAgent` doc and the `shuttleengine/doc.go` placeholder list are updated. Covered. The placeholder list at `docs/overview.md:791-794` is not updated: see F1.
2. **The `agentpolicy/grants.yaml` placeholder and the `hub-dir` read grant.**
   - `TestAgentPolicy_MatchesTenterLymAgentTestData`: the tenter v0.5.1 test data carries the same placeholder and grant, and the two files differ only in comments. Covered.
   - `TestAgentPolicy_GrantsNoPathToTheCredentialDirectory`: `${hub_dir}` is not under `~/`. Covered.
   - Header "still can reach" list: updated. Covered.
   - `docs/overview.md:789-807`, which describes the shipped policy's grants: it does not mention the read of the whole hub. See F1.
   - `docs/tenter-network.md`: about the network section only, so not affected.
   - `PATTERN-tent-exits` and its background: nothing about reading other worktrees. Not affected.
   - Stencils and skills: no text claims a tented session cannot read the prime or a sibling worktree. Not affected.
   - The hub's own `_tenter` copy: out of scope per the record.
3. **The `go.mod` and `go.sum` bump to tenter v0.5.1.** The v0.5.0→v0.5.1 module diff holds only the grants test data, tenter's own escape test, its docs and the `Version` constant. lym has nothing more to follow. Covered.
4. **The new `agentpolicy_hub_linux_test.go`.** `hubforge.CopyHub` is one of the git-spawn tokens in `cmd/lym/hermeticenv_test.go:53-58`, so the package now needs `gitkit.HermeticGitEnv`. `testmain_test.go` adds it. Covered.
5. **Commit messages.** There are no `Pattern-Departure:` or `Loosened-Check:` trailers. `fb4ff0b6a` carries `Root-Cause:`, which names the defect (no placeholder and no read grant on the hub), and the diff removes it. That holds. Commit `02c9fabaf` is a separate matter: see F2.
6. **Declared PATTERN changes.** The directive declares none, so nothing to check.

**Findings**

- **F1.**
  - Severity: LOW.
  - Class: consistency.
  - Location: `docs/overview.md:789-807`.
  - Summary: the overview's account of the shipped agent policy still lists the filled placeholders and grants without `hub_dir` or the read of the whole hub directory. A reader of the repository doc is not told that a tented session now reads the prime and every sibling worktree.
  - Evidence: `docs/overview.md:791-794` ("this machine's paths fill the placeholders that policy declares: the worktree, its records worktree and the Bolt checkout, their git directories, …"), next to the new grant at `internal/tenting/agentpolicy/grants.yaml:223-227` (diff 003).
  - Fix: add the hub directory placeholder and its read-only grant to that paragraph.
- **F2.**
  - Severity: NIT.
  - Class: consistency.
  - Location: commit `02c9fabaf`.
  - Summary: the subject is "fix: run the tenting tests under the hermetic git environment". The `fix:` prefix breaks the range's imperative-sentence subject style, and there is no body saying why the change is forced: the new test's `hubforge.CopyHub` makes the package git-spawning under `cmd/lym/hermeticenv_test.go`.
  - Evidence: `git log` of the range (`02c9fabaf`), the subjects of `git log -30 9f75b6735`, and `cmd/lym/hermeticenv_test.go:53-58`.

Tool calls:
- A grep of `docs`, `pattern` and `PATTERN.md` for test-name inventories and placeholder mentions. My context had no search of docs for test listings or other placeholder lists.
- A grep of `plugins` stencils and skills for claims about reading the prime or other worktrees. My context had not searched the stencils.

I created no throwaway repositories.
