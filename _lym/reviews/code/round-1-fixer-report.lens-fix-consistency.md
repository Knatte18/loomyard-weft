```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the change set against its surroundings.

**LOW: `internal/loomcli/doc.go` was not updated, although `start`/`resume` now emit `paused` from the parked-driver branch (F1) and F7 and the help-text edits name it elsewhere**
- The `# Resume` outcome list still says "halted with a live parked driver: resumed, or refused with `merge_in_progress` or `driver_busy`." With the new `errors.Is(err, shuttleengine.ErrPaused)` branch in `resume.go`, that outcome can also refuse with `paused`.
- The "Start and resume refuse…" paragraph above it names the kinds `owned_elsewhere`, `merge_in_progress`, `driver_busy` and `driver_not_parked`, and never `paused`. Its only mention of a pause is "Each further attempt first repeats the pause, owner and act checks."
- This is the twin of the `docs/overview.md` sentence and the two `Long` help texts the fixer changed.

I found no other disagreement among the places I checked.

Tool calls:
- grep for `driver_busy`/`owned_elsewhere` across `.go` and `.md`: to find other lists of refusal kinds, which my context did not show.
- grep for hand-back and pause wording in docs, contracts and the related packages: to find other descriptions of the rule.
- `sed` of `internal/loomcli/doc.go` lines 84-140 and a grep for "pause" in the related `doc.go` files: the loomcli package doc was not in my context.
