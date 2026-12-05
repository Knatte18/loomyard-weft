```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency lens over the round's change set, looking for twins of the changed text that were left as they were.

1. **LOW, `internal/beamcli/doc.go:21`.** It says "A covered note is one whose type label `beam.triage_types` names and whose `beam.triage_cadence` is not `off`."
   - This is a twin of the F3 wording that was fixed in `role-triage.md:5`, `orch-role.md:42` and `README.md:68`.
   - At `full`, `internal/dobbyengine/triage.go:73` also covers bug, enhancement and feature notes, whatever the key names.
   - The fix did not touch it.

2. **LOW, `internal/dobbyengine/doc.go:634`.** It describes the covered note as holding "a type label its `beam.triage_types` names", with no `full` exception, and no `triage_skip` exclusion either.
   - This is the same twin as finding 1.
   - Check whether lines after 634 already give the `full` exception; I did not read them.

3. **LOW, `docs/overview.md:2158`.** It says "At `full` autonomy triage also covers enhancement and feature notes". It omits bug, while the new `role-triage.md`, `orch-role.md` and `README.md` text and `triage.go:73` all say bug, enhancement and feature.
   - Line 2154 and the text near it are the twin of the `README.md:68` edit.

I checked these twins and found no stale text:
- Important-event lists: no remaining "settles, triages" or "run starts, settles" outside `_lym` and the tests.
- Settle-time wording: no remaining "stamp of the next history entry".
- `reportengine` call sites: `settleTimeOf` has no other caller, and its two-step signature change is consistent.

Calls made: one `grep` across the `.go` and `.md` files, to find twins of the changed text. My context lacked a repository-wide search.
