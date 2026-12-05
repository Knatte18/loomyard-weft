```yaml
lens: fix-consistency
outcome: reported
```

**Task:** check the fix's change set for places where a twin or sibling of a changed text was left as it was.

**Findings (1 of LOW severity):**

- **LOW** — `internal/areacli/doc.go:39`, package doc for `lym area deploy`
  - **Changed text:** `runDeployCommand` now removes each hub-rooted element of a path-list value (`environmentWithoutHubPaths`) and drops a variable only when no element is left.
  - **Stale sibling:** the package doc still says the command runs "with the host's environment but for every variable whose value lies under the hub root", which is the old whole-value rule.
  - **What it gets wrong:** `PATH=/usr/bin:<hub>/bin` is now kept with its hub element removed, and the doc does not say so.
  - **Fix:** reword that line to say that hub-rooted elements of a variable's path-list value are removed, and a variable left with none is dropped.

**Checked and consistent:**

- **F1:** `hostexits.go` and the reed-side consts use the new `HostAttach*` constants. The three `cmd.Name() == "attach"` checks in `cli.go` and the `attachCmd` `Use` all use `areacli.HostAttachVerb`. No other declaration of those names remains.
- **F8:** `doc.go:110-113` still reads correctly ("then starts the hidden place-window child").
- **F3:** the `docs/overview.md` area entry now matches the `doc.go` verb list.

**Tool calls (3 of 6):**
1. `grep` for "deploy" and the old env-filter wording in `doc.go`, and for "placement"/"OpenWindow"/"failed" in `areaengine/hostexits.go`. My context lacked the package doc and the supervisor's window text.
2. A repo-wide grep for the old phrases, to find twins. It turned up only the `doc.go` line above.
3. A Read of `doc.go:28-41`, to confirm the exact deploy-doc wording.

No throwaway repositories created.
