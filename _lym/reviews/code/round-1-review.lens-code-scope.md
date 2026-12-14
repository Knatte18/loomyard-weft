```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. It traces each change in the diff to the Goal point that asks for it, and checks for Goal points that no change builds.

**Goal points** (decision record alone; the record has no `Added after Discussion` entries):
- G1 — D5 whole: the hubs panel's run counts by state, one line per run in flight, halted runs in red, inbox count linked to the hub's Now layout, smallest tile 4×2.
- G2 — D6 whole: `Waiter` gains a worktree copied by `waiterOf`; an older ticket shows its pid.
- G3 — D7 whole: the local expected time is the chooser's median, exported from gateslot.
- G4 — D11 read and render: A1–A6 grouped by kind, oldest first, kind filter in the URL; A1/A2 split by stopclass at the run's beam level; A2 muted and uncounted; A5 read through a new landingshed read with no GitHub call; A4/A6 run links in plain text; actions deferred.
- G5 — a run another machine owns shows from local records alone.
- G6 — Delivers: the three panels, the shipped Now layout with those tiles, and the `docs/hub-view.md` lines.
- G7 — Exports: the gateslot expected-time read, `Waiter.Worktree`, the landingshed PR read, and hubview's `InboxItems`/`OperatorCount`.

**Per change:**
- C1 — `gateslot` `Waiter.Worktree`, `waiterOf`, `doc.go` and `priority_test.go` → G2, G7.
- C2 — `gateslot` `RunHistory`, `RecentRunHistory`, `Expected` and `RunRecord.TierKey`, with `ChooseMachine` calling them → G3, G7. `TierKey` is forced by the gate-runs panel's ended rows.
- C3 — `landingshed/prfacts.go` and its test → G4 (A5), G7.
- C4 — `dobbyengine.LiveNotices`, its `doc.go` line and test → G4 (A4 read). This is a package outside the record's Scope list, but the A4 read needs it, so it is traced.
- C5 — the sentence dropped from `dobbyengine/doc.go` → forced by C4's added line, since `doc.go` sits at the 1000-line cap. Its commit message says so.
- C6 — `hubview` `hub.go` (`ReadRuns`) and `runs.go` (`HubRun`), plus `viewcli` `runs.go`, `hubs.go` and `doc.go` → G1, G4, G5. These are the run reader.
- C7 — `hubspanel.go`, `templates/hubs.html` and the matching css → G1.
- C8 — `gateruns.go`, `templates/gateruns.html` and `gateruns_test.go` → G2, G3.
- C9 — `inbox.go`, `templates/inbox.html` and `inbox_test.go` → G4, G7.
- C10 — `panel.go` (registry and `PanelRequest.Now`) and `pages.go` (`Now`) → forced by C7–C9.
- C11 — the Now tiles in `viewconfig/template.yaml` → G6.
- C12 — `viewconfig.ConfigOpenMaps`, its `configreg` wiring and the `configreg_test` row → forced by C11. The default layout now holds three tiles, and without the fix a `view.yaml` with fewer tiles would not load. Whether the fix is correct belongs to the other lenses.
- C13 — the panel-sizes table in `docs/design/gui/spec.md` → forced by G1's 4×2 and the new gate-runs panel, which made the table stale.
- C14 — `docs/hub-view.md` → G6.
- C15 — `layout_test.go` and `server_test.go` → forced by C7 (the hubs panel's 4×2) and C11 (the new tiles).
- C16 — `view.css` `nav` `flex-wrap` and the new classes → forced by C7–C9.

**Per Goal point:**
- G1 → C6, C7.
- G2 → C1, C8.
- G3 → C2, C8.
- G4 → C3, C4, C6, C9. A6 is partly built (finding F1).
- G5 → C6.
- G6 → C7, C8, C9, C11, C14.
- G7 → C1, C2, C3, C9.

No change traces to nothing.

**Findings:**

F1
- **Severity:** LOW
- **Class:** scope
- **Location:** `internal/viewcli/runs.go:95` (`readAsking` runs only under `pairOf`), with `readAsking` itself at lines 192–217.
- **Summary:** G4 asks for A6 as the spec names it, a session in state `asking` (`docs/design/gui/spec.md:109`; research A6). The reader lists only the sessions under each batten run's task worktree on this machine. It never lists asking sessions under the hub's prime, such as an orch's. The change description states this exclusion as a design choice (`_lym/landing/summary.md:60-61`), but no ruling or added entry narrows A6.
- **Evidence:** `internal/viewcli/runs.go` lines 92–96 and 192–217 in diff piece `011-internal-viewcli.diff`.

Tool calls:
1. Grepped `docs/design/gui` and `docs` for where D11 and the A5/A6 wording are defined, to settle whether a beam's pull request is in A5's scope. My context held the research doc's wording but not the source of D11. A5 needs no finding: the Goal confines A5 to a run's records.

I created no throwaway repository.
