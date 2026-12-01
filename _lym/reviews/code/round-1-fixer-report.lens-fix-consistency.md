```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix-consistency lens over the change set. No fork-added findings above LOW.

**Findings**

1. LOW: `internal/farmserve/serve.go`, the `Run` doc comment (lines 107-109).
   - It says Run "returns nil once that server joined it, and serves once that server drained and exited."
   - `handOff` now also keeps handing over after a drain. That can end in nil when the successor server joins the pairing, or in an error when a refusal comes back.
   - The doc is not false, but it leaves out the drain-then-join and drain-then-refuse outcomes that `handOff`'s own updated doc states. `serve.go` was not touched, so this twin was left as it was.

2. LOW: `internal/gatecli/pair.go`, the `farmPairCmd` `Long` text (line 80).
   - It says "Each start runs the installed lymfarm once its probe passes, and otherwise fetches it from this hub's listener"
   - The updated `doc.go` and `startScriptRun` say the script tries the installed server, then the kept previous one, and only then fetches.
   - The `Long` text omits the previous-binary step, so it disagrees with the `doc.go` text F3 rewrote.

I found nothing else inconsistent in the other changes:
- **F1:** the `FarmFetchPrefix` doc, the script's `fetch_template` line and the test glob agree.
- **F5:** the `daemonwakeups_test.go` list entry, the `PATTERN-daemon-wakeups.md` bullet and `handoff.go` match. The one-second base and eight-second ceiling are the same everywhere.
- **F3/F4:** the `doc.go` text matches `answerHandoff` and `serveBootstrap`.
- **F14:** the test now hands a different pairing to the second serve. Its stderr assertions still hold.

Further tool calls: none. My context already held every file I judged.
