```yaml
lens: fix-consistency
outcome: reported
```

Checked the fix change set for agreement with the surrounding docs and comments.

1. **MEDIUM**: `_lym/landing/summary.md`, "What changes"
   - **Summary:** "It sets in tmux only the fields that changed" and "tmux is spawned only when a field's text changes" are no longer true.
   - **Evidence:** The paragraph this fix added below says every field is set again after a discover signal, and a re-entered session's fields after re-entry. `runBarPush` does that with `pushed = nil` and `maps.DeleteFunc`. `pattern/PATTERN-daemon-wakeups.md` was updated to "or that a fresh session may lack", but these two sentences were not.

2. **LOW**: the same "only when it changes" claim was left in other places
   - **Evidence:**
     - `internal/reedcli/doc.go:14`: "sets each in the hub's tmux server when it changes"
     - `docs/overview.md:714`: "sets each in tmux user options when it changes"
     - `internal/reedengine/bar.go:22`: "pushes each when it changes"
     - `internal/reedcli/barpush.go:3`: "pushes each one into the hub's server when it changes"

3. **LOW**: the `DiscoverSignalFileName` comment in `internal/reedengine/watchdog.go`
   - **Summary:** It names only the discovery loop as the file's waker, but the bar push now watches it too.
   - **Evidence:** The comment says "The watchdog daemon's discovery loop wakes on it." `runBarPush` now opens its watch on `reedengine.DiscoverSignalFileName`. Both package docs were updated, but this declaration was not.

4. **LOW**: `_lym/landing/summary.md`, "Testing", the `barpush_test.go` bullet
   - **Summary:** It lists only the cadence, signal and floor cases.
   - **Evidence:** The test now also covers the discover signal, re-entry, entry during a backed-off wait, and `TestAutonomyToggleWords_DrawsEachLevel`.

Tool calls:
- grep over `docs/overview.md`, `internal/reedengine/watchdog.go` and the other docs and comments: my context did not hold the `DiscoverSignalFileName` comment or the overview's wording.
- `sed` of `docs/overview.md` lines 705-725: my context held only the grep hit for the bar push paragraph.

I created no throwaway repositories.
