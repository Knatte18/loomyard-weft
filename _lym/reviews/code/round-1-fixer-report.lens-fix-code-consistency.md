```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix's change set, with the per-finding set searches rerun.

**Findings whose set I left unchecked:** none. F2 was out of scope as a `decision` finding.

**LOW: `_lym/landing/summary.md`, `## Tests`**
The section does not list the coverage this fix added.
- `TestFlagTriageFilerWait` (`internal/dobbyengine/reinterpret_test.go`) is missing.
- The `AnUnreadableIntakeRecordStillListsNotes` subtest (`intake_test.go`) is missing.
- The `beam-filed` and `landed-followup` rows in `TestHubIntakeDeps_ReadsTheBoard` are missing.

The same file's `## What changes` now describes all three behaviours.

**LOW: `docs/overview.md`, the paragraph opening "The board stamps a note…" (around lines 2394–2399)**
The paragraph says without qualification that an intake-filed note waits until the agent concludes, under any beam's dobby. After the F8 change only the prime's dobby holds such notes (`triage.go`, `if d.geom.Slug == ""`). `internal/dobbyengine/doc.go` now says so, but `overview.md` does not. The gap shows only for an intake note moved under a beam while the agent is still running.

Otherwise the change set agrees with what I searched:
- **Reinterpretation walkers:** the tests in `clonereinterpret_integration_test.go`, `ensure_integration_test.go` and `configsync_test.go` iterate the registry generically, so the two new entries need no list edit there. I read them but did not run them.
- **Changed symbols:** `FiledByRun`, `FilerInFlight`, `markIntakeFiled` and `filingRunsInFlight` have no consumer outside the sites the fix already covers.
- **Wait descriptions:** the role file, README, `template.yaml`, `beamsetting` and the package docs contain nothing that contradicts the new behaviour.

Tool calls used (5 of 6):
1. Grep for every description of the filer wait across the repo: my context only had hits for some terms.
2. Passages from `overview.md`, `beamcli/doc.go`, `beamsetting.go` and `doc.go`: my context had only fragments.
3. Grep for tests and consumers of the reinterpretations and changed symbols: not in context.
4. The three tests that walk every reinterpretation: not in context.
5. Grep for the `IntakeRecord` wiring: not in context.

I created no throwaway repository.
