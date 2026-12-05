```yaml
lens: fix-affected-set
outcome: reported
```

Findings for lens fix-affected-set. The searches covered the F2, F3 and F1/F7 sets, and one finding is open.

1. **LOW** — `internal/beamcli/doc.go:21`, "A covered note is one whose type label `beam.triage_types` names and whose `beam.triage_cadence` is not `off`."
   - F3's premise is that every text defining triage coverage lacks the `full` exception.
   - The fix covered `role-triage.md`, `orch-role.md` and `README.md`. `internal/beamcli/doc.go:21` was left unchanged.
   - It still omits the `full` additions (bug, enhancement and feature notes whatever the key holds) and the `triage_skip` exclusion.
   - Evidence: `internal/dobbyengine/triage.go:73` states the covering labels are `triage_types` together with bug, enhancement and feature.
   - `internal/dobbyengine/doc.go:634` has the same gap, but the next line, `doc.go:636`, already gives the `full` rule, so it reads as covered.

2. **LOW** — `docs/overview.md:2158`, "At `full` autonomy triage also covers enhancement and feature notes".
   - It omits `bug`, which the same F3 sites now name and `triage.go:73` includes.
   - The fix did not touch it, but it is a sibling of the changed text.

Checked and holding:
- **F2**: no text still lists settles or triages as always important.
  - The grep for "settles, triages", "settles and triages", "run starts, settles" and "always important" found nothing.
  - `docs/overview.md:309` and `:334` say only "importance mark" and "`--important`".
  - The `importantKinds` comment, `Important` doc comment, `doc.go`, `digest.go` help and flag text, and the summary were all updated.
- **F1 and F7**: `settleTimeOf`, `stopIndexOf` and `movedOnAt` have call sites only in `internal/reportengine/orchsettles.go`.
  - No other caller of the changed `settleTimeOf` signature exists.
  - `entryStamp` is untouched for its other users.

I did not check `internal/reportengine/digest.go:278`, which treats `KindSettle` and `KindTriage` specially in digest grouping. It is not an importance listing, so it is outside F2's set.

Calls made (none created a throwaway repository):
1. `grep` for the F2 phrase set, `triage_types` sites and the F1/F7 symbols. My context lacked a repository-wide search for them.
2. `grep` for "important" in `docs/overview.md`, plus `sed` of `internal/dobbyengine/doc.go:632-636`, `internal/beamcli/doc.go:20-22` and `docs/overview.md:2156-2159`. I needed the exact wording of the stale candidates.
