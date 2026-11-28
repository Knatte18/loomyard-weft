```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each thing the diff changes, I traced what reads or describes it and checked whether the diff leaves any of it wrong.

**Per change, the affected set and whether it is covered:**

- **`Geometry.FrictionDir`, the new field** (`internal/websterengine/geometry.go:58`)
  - Production builders:
    - `internal/hubgeom/webstergeom.go:41` sets it. Covered.
    - `internal/standalonegeom/webstergeom.go:34` leaves it empty, as the field doc says. Covered.
  - Consumers of the hub geometry:
    - `internal/webstercli/wiring.go:160`, `internal/loomcli/wiring.go:726` and `internal/loomcli/subjects.go:216` all inherit the field from hubgeom. Covered.
  - Test fixtures that build a Geometry literal (`internal/testkit/shedfake/shedfake.go:514`, the websterengine and loomcli tests) leave it empty. That keeps their old behaviour. Covered.
  - The value matches the friction directory loom and webstercli use: `internal/loomengine/config.go:352`, `internal/webstercli/wiring.go:127` and `internal/loomcli/drivewiring.go:266`. Covered.
- **`splitRecordsSidePaths` drops changed friction notes** (`internal/websterengine/findingtext.go:226`)
  - Its one caller is `AcceptPendingAudit` (`internal/websterengine/auditledger.go:151`). That function's doc comment is updated at `auditledger.go:95-96`. Covered.
- **`pendingPathsWayForward` adds the `noteKeptFriction` branch** (`internal/websterengine/runlevel.go:1313-1320`)
  - Callers through `pendingFindingsText`:
    - run entry, `runlevel.go:621`;
    - run-exit audit, `runlevel.go:1149`;
    - `pendingAuditFindingsError`, `runlevel.go:1234`.
  - All three get the same behaviour as accept-audit, so the way forward and accept-audit agree. Covered.
  - The function's doc comment is updated at `runlevel.go:1279`. Covered.
  - `findingsClause` and `pathSuffix` (`findingtext.go:70-97`) render the new note as `path: note`. That matches the test constant `kept`. Covered.
- **`noteKeptFriction`, the new message**
  - Asserted by `TestAcceptPendingAudit_RecordsSidePath`. No other test or fixture asserts `noteChangedRecords` for a path under a set FrictionDir, so no existing assertion goes stale. Covered.
- **Package doc** (`internal/websterengine/doc.go:153-154`)
  - The records-side passage is updated. The surrounding lines 127 (`MasterNotePaths` admission) and 155-157 still hold. Covered.
- **`lym webster accept-audit` help text** (`internal/webstercli/acceptaudit.go`)
  - No test asserts the dropped wording ("moves HEAD back to that head", "a repeated call is harmless"). The grep found no Go reader.
  - No stencil, spec or skill under `contracts/` or `plugins/` names accept-audit. The only matches are under `docs/research/`, which are measurement records and exempt. Covered.
- **The repository's rules**
  - `PATTERN-refusal-way-forward`: the diff adds no refusal. The kept path's way forward names only `lym webster accept-audit` and reentry, and no denied form. Covered.
  - `PATTERN-run-records`: the diff writes no friction note. It only stops a way forward from deleting one. Covered.
  - `PATTERN-cwd-resolution` and `PATTERN-code-conventions`: the path comes from loomengine's accessor through the Location, with no hard-coded segment. Covered.
  - Declared PATTERN changes: the directive declares none, so there is nothing to land. Covered.
- **Commit messages and departures**
  - The range's three commits carry no `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed. No test limit is widened. Covered.
  - Whether a `Root-Cause:` trailer is needed sits outside this lens.

Findings: none.

Tool calls:
1. Grepped for any test or reader of the dropped help-text phrases, and printed the `doc.go` lines around the changed passage (118-160). My context held only the doc's diff hunk.
2. Listed `contracts/` and grepped the markdown for accept-audit, to look for stencils or specs describing the behaviour. My context had none.
