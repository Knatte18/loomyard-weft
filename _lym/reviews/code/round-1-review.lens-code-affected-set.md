```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: for each change, the code, tests and docs that use or describe it, and whether the diff leaves any of them wrong.

**Per change, the set found, covered or not**

1. **`Session.StrandAlive` renamed to `StrandPresence`** (`internal/orchengine/watcher.go:82`): covered.
   - Implementers `runnerSession` (`internal/orchcli/session.go`), `fakeSession` (`watcher_test.go`) and `flakySession` (`watchloop_test.go`) are all updated.
   - The renamed test `TestRunnerSession_StrandPresence` is updated.
   - The only other mention is `docs/benchmarks/test-redundancy.md:1701`. It is a measurement report, which the rule's exception covers.
2. **`relaunchOrch` and `restartForWatcher` take a new `note` argument**: covered.
   - Every caller passes it: `internal/orchcli/watch.go:203,230,307` and `internal/orchcli/start_test.go:880`.
   - Both doc comments and `launchOrch`'s comment say what happens to the note.
3. **New stencil `orch-template-exit-relaunch`**: covered.
   - The embed and the registry entry are in `contracts/stencils/stencils.go`, and the name constant is in `prompt.go`.
   - It is read at call time through `stencilstore.Read`, as PATTERN-stencil-ownership requires.
   - Its header matches the convention of `orch-template-usage-limit-wake.md`.
   - No other list of orch stencils exists; a search for the sibling stencil's name finds only `stencils.go` and `prompt.go`.
4. **`fill` gains an `optional` parameter**: covered. Its only callers, `writeFilled`, `render` and `RenderExitRelaunchNote`, are all in `prompt.go` and all updated.
5. **The watcher no longer exits on every not-live strand; an exited one is relaunched**: covered.
   - These texts still hold, because a removed strand reads down:
     - `internal/orchcli/stop.go:2,39` ("the watcher then notices and exits on its own");
     - the `beam stop` long help at `internal/beamcli/cli.go:456`;
     - `docs/overview.md:824-833`, which says nothing about the session ending.
   - `internal/orchengine/doc.go` and `internal/orchcli/doc.go` gain sections on the relaunch.
   - The orchcli doc's "the last note" matches its existing wording at line 29.
6. **New `WatcherExit` reasons**: covered.
   - The readers are `internal/orchcli/status.go:68,117`, `internal/orchcli/start.go:713`, `internal/orchcli/watch.go:319` and `internal/battencli/overvieworch.go:150`.
   - All of them show the value as free text; none of them parses it.
7. **Beam button group gains `stop`**: covered.
   - Both `template_posix.yaml` and `template_windows.yaml` carry the same entry.
   - `internal/reedengine/config_test.go:112` lists it.
   - The `buttons:` header comment (`template_posix.yaml:23`) still holds.
   - When the prime's group is empty, the prime falls back to the beam group. The new button then stops the prime's orch and dobby, which its confirm text states correctly.
8. **File-length ratchet for `watcher.go` lowered from 1463 to 1462**: covered.
   - `wc -l` reads 1462, so the change lowers the entry with the file, as PATTERN-file-length requires.
   - Tightening a limit needs no `Loosened-Check:` trailer.
9. **The rubric's other checks**: nothing to flag.
   - **Stencil wording:** the note names the beam's stop button and `lym beam stop <slug>` for a beam, and `lym area stop` (or, for a hub that runs in no area, the prime's stop button) for the whole hub, as the amended entry asks. It drops no rule.
   - **Declared PATTERN changes:** none are declared, so none are owed.
   - **Commit messages and departures:** the two commits in the range carry no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is owed.

**Findings**

None.

**Tool calls**
1. Grep for leftover `StrandAlive` references, the callers of the two re-signed functions, lists of orch stencils, button docs and watcher-exit wording, because the manifest did not cover what lies outside the diff.
2. Grep for `WatcherExit` readers and for docs mentioning the stop buttons, plus the reed `buttons:` header comment, to find what reads the changed exit reasons and button groups.
3. Grep of `docs/overview.md`, `internal/hibernatecli/doc.go` and `internal/beamcli/hubstop.go` for stop-button and watcher text, to check the docs that describe them.
4. Read of `docs/overview.md:824-840` and a grep for "stop button" mentions, to confirm the overview says nothing that the relaunch makes wrong.

I created no throwaway repositories.
