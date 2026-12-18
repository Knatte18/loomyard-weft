```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I mapped each change in the diff to the decision record's goal points and its one `Added after Discussion` entry.

**Per change**

- **C1** `runproc` in-process record: `InProcessRecord`, `Record.InProcess`, `End` and `QuitRecord` leave such a record alone, plus the doc, the pattern line and the `end_test` row. Traces to G1 and G3: an end of one run never reaches the dobby.
- **C2** `battencli` `RunPassInProcess`, in-process registration and removal, panic recovery to exit 2, and no dobby-live check at the end of an in-process pass. Traces to G1 and G3. The `newBattenCLI` and `command()` split is forced by C2.
- **C3** `stopOnCancel` and the driver returning on an ended context (`drive.go:224`). Forced by C1: an end no longer signals the pass, so a cancel needs another way to stop it.
- **C4** `DriveVerb` releases the driver lock on a panic. Traces to G3.
- **C5** `shedverbs.LoopSpec.Dir` and batten setting it. Forced by G1: the dobby's working directory is no worktree. It keeps G2 (a run's children unchanged).
- **C6** `beamcli` `spawnPass` runs in process, moved to `dobbypass.go`. Traces to G1. The file move is forced by the length ratchet (PATTERN-file-length).
- **C7** The binary-replaced hold: `BinaryReplaced`, `passesHeld`, `reexecFailed`, `len(d.flights) == 0` before a re-exec, and the holds in spawn, start and resume. Forced by G1. Detached passes survived a re-exec; in-process passes would be cut short, which would end runs (against G3). The hold is the only way a re-exec can then happen. No finding.
- **C8** The network-wait code moves to `sheddriver/drivewait.go`. Forced by the length ratchet once C3 added lines to `drive.go`.
- **C9** The docs, doc.go and pattern edits (overview, cli.go package text, dobbyengine doc, PATTERN-child-processes, PATTERN-daemon-wakeups, PATTERN-dobby-runs) and the lowered ratchet entries. Forced by C1–C8.

**Per decision**

- **G1** (the dobby drives every run inside its own process, one goroutine per run): built by C2, C5, C6 and C7.
- **G2** (a run's own children unchanged): kept by C5; no change alters how children are spawned.
- **G3** (one run's panic or error ends that run, never the dobby or another run): built by C1, C2 and C4, but only partly (F1).
- **B1** (no test cut or replaced): held. The test diff only adds an `end_test` row and lowers ratchet entries.
- **B2** (`lym batten run &lt;slug&gt;` stays as a hand verb): held (`cli.go` package text, `driveRun` hand path).
- **B3** (before and after figures), as amended by the parent's entry (before figures now, after figures in E3): `summary.md` `## Figures` gives the before figures read with ps. That is the dobby at 361 MiB, four children, five processes and 1536 MiB, with the runs going at the time named. The nine-run figure is named as derived, and the after figure is deferred to E3.
- **Ruling** (amend note `dobby-pass-wave-followup-004f87`): done. The note's body now holds the after-figure request.

**Findings**

- **F1** — MEDIUM, class scope, `internal/battencli/inprocess.go:47`.
  - **Summary:** goal point G3 is only partly built. `RunPassInProcess` recovers a panic only on the goroutine that calls it, so a panic in any goroutine the pass starts still ends the dobby.
  - **Evidence:** the change description's `## Open risks` admits it: "A panic in a goroutine a pass starts on its own, or a data race between passes in shared code, still ends the whole dobby." In `inprocess.go`, the only `recover` is the deferred one in `RunPassInProcess`. The goroutine `stopOnCancel` starts has none.
  - **Fix:** either contain panics in the goroutines a pass starts, or have the parent rule on accepting the gap.

Outside this lens: the change description gives the before per-pass range as "283 to 313 MiB", but the amended E3 body says "about 287 to 313 MiB".

No throwaway repositories created.

Tool calls:
1. `lym board get dobby-pass-wave-followup-004f87`: to check the ruling's note amendment, which the manifest did not include.
