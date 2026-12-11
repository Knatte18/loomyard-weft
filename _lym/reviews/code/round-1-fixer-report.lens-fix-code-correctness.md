```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the fix change set (fork, lens `fix-code-correctness`).

1. **MEDIUM.** Changed text: `internal/gatecli/redfirstdotnet.go`, `run.confinement = c.request.run.confinement.ForTree(checkout)`, with the `gatecli/doc.go` line "A C# red-first run holds its base's checkout there."
   - **Summary:** a policy with a `read_only` entry under `${worktree}`, such as `${worktree}/.git`, now makes tenter refuse every C# red-first start.
   - **Evidence:** the base checkout holds no `.git`, since `gitrepo.WriteTreeAtRevision` writes only tree blobs. tenter v0.2.0 README, `read_only`: `missing` defaults to `refuse`, and "a path that does not exist ... refuses the start with 125". The README's section on keeping git's hooks and config read-only tells callers to list the worktree's `.git`.
   - **Effect:** before the fix the placeholder named the hub worktree, where the path exists. No check start runs with the new value, so the 125 surfaces as a failed tier run, not as a refusal with a way forward.
   - **Not covered:** `TestDotnetRedFirstCallRun_…` asserts only the placeholder value.

2. **MEDIUM.** Changed text: `internal/driftengine/capture.go`, the `confineStep` preflight in `RunCapture`, with the `fail(...)` wrapper in `internal/driftcli/cli.go`.
   - **Summary:** in the detached capture, a tenter refusal now reaches the caller cut to 400 runes, which drops the approve command at the end of the message.
   - **Evidence:** with no record written, `StartCapture` takes the text from `readChildReport`, which applies `boundOneLine(text, childErrorMaxRunes)` (`spawn.go`). That cuts from the end. The refusal from `checkStart`, prefixed with `drift: the capture command cannot start: `, ends with the `TENTER_CONFIG_DIR=… tenter approve` way forward and runs past 400 runes with real paths.
   - **Effect:** before the fix, the whole cause was in the record's `Reason` and `FailedCaptureError` carried it. Now only the child log holds the whole text.

No other findings. The other changed branches and callers held on the inputs I traced: `Line` output is unchanged for session launches, and the `webstercli` and `weaverengine` callers still match `ErrRenameToolMissing`.

Tool calls (no throwaway repository created):
- tenter README `placeholders` and `read_only` rules, plus a grep for repo policy examples: my context held only grep hits from that README.
- grep of the rename sentinel callers, `readChildReport` in `spawn.go` and the `weaverengine/run.go` caller: my context did not show which end the child report is cut from, or those callers.
