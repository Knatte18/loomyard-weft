```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens, what the diff's changes force outside the lines it touches.

**List, per change**

1. **New `proc.PIDInNamespace` (Linux and Windows).**
   - Sole caller: `liveHolder` (`resume.go:336`). Covered.
   - Windows stub and the package doc's `PIDNamespace` paragraph: covered.
   - `PIDNamespace`'s own comment (`proc_linux.go:70`): not covered, see F1.
2. **`liveHolder` signature, now `(pid, held, proven)`.**
   - Three callers, `registryHoldsLiveEntry`, `checkResumable` and `sessionHolder`, all updated. Covered.
   - The table tests in `resume_test.go` use entries with no `pidDomain`, so they keep the old lookup. `resume_unix_test.go` keeps its signature. Covered.
3. **Pid returned by `SessionHolder`, now the reader's own.**
   - `Run.SessionHolder` passes it through.
   - `relaunch.go:40` refuses and prints it, which is now a pid the operator can act on.
   - `stepstop.go:187` discards it and uses only `held`. A live confined session now lands in `Held`, as that function's comment asks.
   - `orchcli/start.go:206` hands it to `registerOrch`, then `runproc.processRecord`, which reads start time and group by the caller's pid. A translated pid is the right input there.
   - All covered.
4. **`SessionHeldError.PID` and its message.**
   - `endOwnHolder` passes it to `runproc.IsRegistered`, which compares it with the registered pid. Both are now translated the same way, so they match.
   - `endOrch` ends by the registered record, not by this pid.
   - `crashresume.go:46` sets only the copy fact.
   - The comments in `engine.go:443-470` say "live process on this machine" and still hold.
   - All covered.
5. **`registryHoldsLiveEntry` now sees confined sessions.**
   - Its one caller is `sessionProjectDir`, which serves the background, audit, session-name, usage and remote-control readers.
   - The comment at `transcriptread.go`, "A running session has a live entry in the sessions registry of that directory alone", becomes true for confined sessions too. The change description states this effect. Covered.
6. **Package doc of `claudeengine`.**
   - Resume and holder paragraph: updated.
   - Prober paragraph (`doc.go:509`): not covered, see F1.
   - `prober.go:38`, "names no process or an unrelated one here", is still true of the raw pid. Covered.
7. **Rule documents, stencils and specs.**
   - My search of `docs` (research left out), `contracts`, `pattern` and `PATTERN.md` found none that describes the holder lookup.
   - No file shape changed, no stencil is touched and no PATTERN change is declared.
   - The commit carries no `Pattern-Departure:` trailer and none is needed. Its `Root-Cause:` trailer names the defect the diff removes.

**Findings**

- **F1. Severity NIT, class `consistency`.**
  - **Location:** `internal/proc/proc_linux.go:70`, also `internal/shuttleengine/claudeengine/doc.go:509`.
  - **Summary:** two untouched comments still say that a pid from another namespace is meaningless to the reader, which the new translation contradicts.
  - **Evidence:** `proc_linux.go:70` reads "A pid recorded under another name identifies no process to the caller." The next function, at lines 77-81, finds that process for a namespace below the caller's. `doc.go:509` gives "since its pid means nothing to the reader" as the prober's reason, while `doc.go:498-499` says the holder lookup resolves the same pid.
  - **Fix:** say the pid cannot be looked up directly, and that the prober does not translate it.

**Tool calls (2 of 6)**

1. Searched docs, contracts, pattern, `internal` and `cmd` for prose on live holders and the session registry. My context held only symbol-name matches.
2. Read the `registerOrch`, `orchRegistered` and `endOrch` wiring in `orchcli/cli.go`, and listed the callers of `sessionProjectDir` and the confinement sites. My context held the consumers but not this next hop.

I created no throwaway repository.
