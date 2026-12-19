```yaml
lens: forced-edits
outcome: reported
```

Task: review the plan through the forced-edits lens.

Findings:

1. **MEDIUM**, card 2 (`Stop` mapping): the card says the `halt`, `stuck` and `fail` helpers in `stuck.go` map a `landingcore.Stop` to its `*ending`, but none of them is listed under `**Edit:**`.
   - The helpers that take this mapping are `internal/landingshed#halt` (stuck.go:57), `internal/landingshed#stuck` (:48), `internal/landingshed#fail` (:39), `internal/landingshed#landingHalt` (:65), `internal/landingshed#lockEnding` (:77) and `internal/landingshed#gateEnding` (:93).
   - The halt kind reaches `landingHalt` as a `HaltKind`, and the core returns the kind's name as a string, so a string-to-`HaltKind` mapping is also forced.
   - Cards 5 and 7 lean on the same mapping: `LockRecheck` returns `HaltLockUnreadable` or `HaltLockNotOwned` where `parentGuard.stillHeld` returns a `HaltKind`.
   - Fix: list these member glyphs on card 2, plus a planned handle for the kind mapping.
2. **MEDIUM**, card 14 (rig): the card moves `beamHub` and `beamPairSlug` out of `internal/fabriccli/hubtemplates_integration_test.go` and says the file "is then empty and deleted", but it carries no `**Delete:**` of that file.
   - The file holds only those two declarations, at lines 15 and 17–24, per `lym quarry resolve` of `internal/fabriccli_test#beamHub` and `#beamPairSlug`.
   - Fix: add `**Delete:**` with `internal/fabriccli/hubtemplates_integration_test.go`. Card 14 should also say which file their callers in `anchor_integration_test.go` and `hubpull_integration_test.go` now reach them through.
3. **LOW**, card 17 and D11: the new rows in `pushrules_test.go` add recorded git stderr texts, but the inventory row that governs those texts still names only the old files.
   - The row is `docs/research/no-fake-other-modules/fabric-batten.md:42`, "Transport and push-rejection stderr texts", whose test-file column names `gitexec/transport_test.go` and `gitrepo/pushretry_test.go`.
   - No card updates that row. Card 22 edits `fabric-batten.md` only in its `fabriccli` section.
   - The row says the texts are "Recorded stderr with source lines", yet `pushretry_test.go`'s rows carry no source comment (exploration). Card 17's Intent keeps those rows as they are, so the row's claim is already false there and stays false.
   - Fix: card 17 adds `gitrepo/pushrules_test.go` to the row, or names the gap.
4. **LOW**, cards 1 and 24 (figures file): the overview says "the `Describe` writer copies into the change description" from `_lym/landing/test-cut-figures.md`, but no card or stencil points the Describe writer at that file.
   - `_lym/landing/` does not exist today, and the path is no `lymdirs` name.
   - D8 asks that the figures appear in the change description, so that hand-off depends on nothing a card changes.
   - Fix: say in card 24 how the figures reach the description, or put them where the description writer reads.
5. **LOW**, cards 2–7 (`internal/landingshed/doc.go` under `**Uses:**`): each card moves rules that `doc.go` describes as landingshed's into `landingcore`.
   - The prose sits at doc.go:131–136 (narrowing trust) and 157–170 (the gate's reruns), per the inventory lookup.
   - Only card 20 edits that `doc.go`, and only to add a paragraph on rigs and fakes.
   - A `doc.go` under `**Uses:**` that the card makes wrong passes the gate (`doc-go-unlisted`), so nothing catches it.
   - Fix: list the `doc.go` under `**Extends:**` on card 2, with one line saying landingcore decides and landingshed reads and acts, or widen card 20's step 5 to that.

Tool calls beyond context:
- One bash call: grepped `internal/gitkit` for a `gitrepo` import (none, so card 18's internal rig has no cycle); checked `_lym/landing` (absent) and that `docs/research/README.md` exists; read `AssertImportAllowlistNoStale`'s floor (one parsed file, so an empty allowlist is valid); read `teardown_enforcement_test.go`'s scan (no effect on a new `rules.go`); read `loomcore`'s testmain package clause; listed `stuck.go`'s functions for finding 1.
- One `lym quarry resolve` call (it printed no output through `jq`) and one re-run of it: confirmed that every new `fabriccore` handle is not found yet, so no `create-already-exists`, and that the existing glyphs the cards cite resolve, including `beamHub` and `beamPairSlug` in `hubtemplates_integration_test.go`.
- One more `lym quarry resolve` call: checked the remaining glyphs the cards cite (all found) and that the `doc.go` path targets are valid paths.
