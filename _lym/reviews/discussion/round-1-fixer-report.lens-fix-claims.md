```yaml
lens: fix-claims
outcome: reported
```

Fork task: check that every claim the fix added holds against the code at HEAD (fix-claims lens).

Five findings:

1. **[BLOCKING] D4, "Once the farm holds a release, `lymfarm.previous` holds only the `lymfarm` of an earlier verified release".** The claim fails on the old-frames migration path, which F4's premise names.
   - In that migration, the swap runs in the pre-change farm's code. That code keeps the pre-change build as previous (`internal/farmserve/update.go` swap, keep-previous path).
   - The restarted farm already runs the release's `lymfarm` when it takes the pin and the release. D4 describes no further swap that would remove that previous.
   - So the farm holds a release while `lymfarm.previous` is the pre-change build. `restorePrevious` (`internal/farmserve/update.go:482-495`) and the start script's `for binary in "$server" "$previous"` loop (`internal/gatecli/pair.go`) can still bring it back.
   - The rule is stated only for the moment of a swap, so it needs to apply when the farm first stores a release too.

2. **[MEDIUM] D7, "for a live listener whose recorded binary identity differs from the installed `lym`".** The listener's state record has no binary identity field.
   - `farmlisten.State` (`internal/farmlisten/state.go:45-79`) records PID, Address, TokenSHA256, Started, Farms, ActiveRuns, Draining and similar fields, but no executable path or identity.
   - The sentence reads as if the field already exists. The record needs to say the listener records it, as new.

3. **[MEDIUM] D1, "reads the highest serial the farm's Hello names, from the listener's state record".** The state record keeps none of the Hello's serials.
   - It keeps only `Farm{Machine, BuildID, Protocol, Slots, Threads, ...}` from the Hello (`internal/farmlisten/state.go:190-200`).
   - The record is per hub (`Paths` under the hub scratch dir, state.go:35-41), and the deploy runs per machine. D1 names neither the new field nor which hub's record the deploy reads.

4. **[LOW] D5, "that script fetches and installs its hub's build whenever the installed server differs and no server holds the lock".** The claim leaves out one condition.
   - The old script also skips the fetch when the build is in the farm's refused record: `[ "$installed" != "$sha256" ] &amp;&amp; [ -z "$refused" ] &amp;&amp; unlocked true` in `internal/gatecli/pair.go` `startScriptRun`.
   - The claim is broader than the code, though it doesn't change the conclusion.

5. **[LOW] Acceptance criteria, Review line "runs `lym quarry toc` on a Go source file inside a container … and prints that file's table of contents".** The check as written can't run without a repository.
   - `toc` takes a repository-relative path and resolves a repository root (`internal/quarrycli/toc.go:16-35`, `planglyph.TOC(root(), args[0])`). Its output is quarry's JSON rendering.
   - The criterion should say that a repository checkout is mounted in the container.

I created no throwaway repositories.

Tool calls:
- grep for the listener record type: my context didn't have where `readListener`'s record type is defined.
- grep for `readListener`, `liveListener` and the farmlisten state fields: same reason, plus whether the record has a binary identity or Hello serials.
- read `internal/farmlisten/state.go` (`State` and `Farm` structs): to check the claims about recorded binary identity and Hello serials.
- read `internal/quarrycli/toc.go`: to check what `lym quarry toc` takes and prints.
