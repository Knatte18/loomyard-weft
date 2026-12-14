```yaml
lens: code-correctness
outcome: reported
```

Task: check the correctness of every function, branch and error path the diff adds or changes.

**What I traced**
- `forAgent`, the new `PlaceholderHubDir` entry (`internal/tenting/tenting.go:462`): correct in every case I ran.
  - Policy declares `hub_dir`, boltDir `/h/_bolt`: the value becomes `/h`. Correct.
  - Policy does not declare it: no value is added. Correct.
  - Empty boltDir: the function returns before the map at the `boltDir == ""` check. Correct.
  - Trailing-slash or relative boltDir: this input never arrives. In-hub callers pass `cfg.BoltDir` = `dirs.Board`, which is built by `fabriclayout.BoltDir(HubPath)` = `filepath.Join(hub, "_bolt")`. That value is cleaned and absolute, so `filepath.Dir` gives the hub (`internal/fabricengine/junctionnames.go:62`, `internal/fabriclayout/hubpaths.go:52-53`). Correct.
  - Failure paths: the new value adds no call that can fail. No new error path. Correct.
- `PlaceholderHubDir` constant and doc line: the value `hub_dir` matches the placeholder name in the policy (`grants.yaml`). Correct.
- `grants.yaml` `hub-dir` grant (`path: "${hub_dir}"`, `access: [read]`): it parses equal to tenter v0.5.1's test data, since the module diff shows only comment differences. No write grant changes, and the `read_only` entries under `${bolt}` stay in force. Correct.
- `TestForAgent` row `SetsTheHubThatHoldsTheBolt`: the expected value comes from the `"hub": filepath.Dir(bolt)` stand-in. That uses the same formula as the production code, so the row confirms the value but cannot catch a wrong derivation. That is a test-economy question for the handler, not a correctness defect.
- `TestAgentPolicy_ATaskSessionReadsTheHubAndWritesNoOtherWorktree`:
  - Without the grant: the prime file is missing from `Readable`, so the test fails. Correct.
  - With a write grant on the hub: the probe reports the prime file in `Writable`, so the test fails. Correct.
  - Hub value: `h.BoardDir()` = `h.Path/_bolt`, so `Dir` = `h.Path` and the `Values` assertion holds. Correct.
  - Host without enforcement: the test skips. That is intended, not a defect.
- `TestMain` calling `gitkit.HermeticGitEnv()`: it runs once, before `tmuxkit.Main`. Correct.

**Findings**

None.

**Tool calls**
- grep for where `configengine.Dirs.Board` is set: my context did not show whether boltDir is always cleaned and absolute.

No throwaway repositories were created.
