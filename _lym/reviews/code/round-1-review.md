---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-scope
    location: internal/landingshed/prsession.go#sessionSpec
    summary: Three sessions a recipe row spawns still leave RowName unset and record their role, namely the PR-Review session, the merge conflict resolver of Parent-Align, Parent-Merge and Finalize, and the Friction-Reflect row's reflection agent, and the change description's list of sessions that keep their role names none of them
    fix: "Fill RowName at the three spawn sites. (1) internal/landingshed/prsession.go sessionSpec: add `RowName: p.name` to the returned shuttleengine.Spec; p.name is row.Name, per internal/shedrecipe/entries_prreview.go:29. (2) internal/mergeresolve: add a `RowName string` field to Deps in deps.go, with a doc comment saying it is the recipe row the conflict session serves and is recorded as its kind, empty for none, and set `RowName: deps.RowName` in buildConflictSpec in spec.go. In internal/landingshed/deps.go, have newResolver set mergeresolve.Deps.RowName from a row-name argument. Today its callers pass a caller label: \"NewFinalize\" at finalize.go:153, \"NewParentAlign\" at parentalign.go:102, and producer at parentmerge.go:64. So pass finalizeName and parentAlignName at the first two and producer at the third, either as a new parameter or by making the existing one carry the row name. That producer is the Parent-Merge row's name is unverified, since parentmerge.go around line 64 was not read. (3) internal/frictionengine: add a `RowName string` field to Deps in deps.go and set `RowName: deps.RowName` in buildReflectionSpec in spec.go. In internal/loomcli/run.go reflectFriction, set `RowName: loomshed.NameFrictionReflect`, the constant at internal/loomshed/loomshed.go:38. reflectFriction is reached only through reflectFrictionRow, the Friction-Reflect row's closure wired at internal/loomcli/wiring.go:1048. That loomcli already imports loomshed is unverified. Then add these three sessions to the \"The row name is filled where a run spawns a session\" list in _lym/landing/summary.md."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: handler
    location: internal/shuttleengine/spec.go#Spec
    summary: The board entry is a bug (labelled bug, its Seen section reports the defect), but no commit of the range carries a Root-Cause trailer naming the defect the fix removes
    fix: "On the commit that lands F1's fix, add the trailer `Root-Cause: shuttleengine.Spec carried no row name, so the claude engine's sessionKind could only return the strand's role, and every session recorded its role, such as darn, as its kind instead of its row name, such as Darn-Write`. No other change to spec.go is needed; the location names the struct whose missing field the trailer names."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/shuttleengine/claudeengine/statusline_test.go#TestSessionKind
    summary: TestSessionKind is a per-helper test whose rows AnOrchRecordsItsRole, ARoleWinsOverTheConfigRole and NoNameIsASession repeat branches the public-surface tests TestOpenLaunch (command_test.go:773) and TestPrepare_ExportsTheResolvedAccount (accountenv_test.go:235) pin, and the one branch only it holds, the row name winning, leaves the Prepare wiring at claudeengine.go:297 untested
    fix: "Delete statusline_test.go. In internal/shuttleengine/claudeengine/accountenv_test.go, have TestPrepare_ExportsTheResolvedAccount, or a new case beside it that calls Prepare the same way, launch a spec with `RowName: \"Darn-Write\"` and `Role: \"darn\"` and assert the status line command carries `--kind 'Darn-Write'`. That one case pins both the order and the wiring. Unverified: whether that test's structure takes a second case without a new helper, since only its assertion at line 235 was read here. Also unverified: that the moved assertion still fails once sessionKind stops preferring the row name."
---

### [MEDIUM] Three row-spawned sessions are left out of the row-name fill

**Location:** `internal/landingshed/prsession.go#sessionSpec`, `internal/mergeresolve/spec.go#buildConflictSpec`, `internal/frictionengine/spec.go#buildReflectionSpec`

**Issue:** The board entry asks for the row name to be filled "wherever a run spawns a producer, perch or fixer", and it names landing and loom among the places.
The PR-Review row's own session (`prsession.go:156-166`) leaves `RowName` empty, although `p.name` holds the row name.
So does the conflict-resolution fixer that Parent-Align, Parent-Merge and Finalize start through `mergeresolve` (`spec.go:217-228`).
So does the reflection agent the Friction-Reflect row starts through `frictionengine` (`spec.go:361-372`).
Each still records its role as its kind, so the ledger groups them coarser than the docs say.
The change description's "Design decisions" list of sessions that keep their role names the operator's session, `shuttle open`, the detached card fixer, standalone runs and the arbiter, but none of these three.
Its claim that the row name is filled where a run spawns a session therefore overstates the diff.
This is one enumeration gap in how spawn sites were found, so it is filed once.

### [MEDIUM] No Root-Cause trailer on a bug fix

**Location:** `internal/shuttleengine/spec.go#Spec`

**Issue:** The answer key is a decision record alone, and it asks to fix a bug: the entry is labelled `bug`, and its Seen section reports that `--kind` records the role instead of the row name.
No commit in `ee7f5e353..HEAD` carries a `Root-Cause:` trailer, which the rubric requires for such an entry.

### [LOW] TestSessionKind tests a helper the public surface could pin

**Location:** `internal/shuttleengine/claudeengine/statusline_test.go#TestSessionKind`

**Issue:** Three of its five rows repeat branches the existing `Prepare` and `OpenLaunch` tests already assert through the status line command.
The one new behaviour, the row name taking precedence, is pinned only on the unexported helper.
Breaking `Prepare`'s `spec.RowName` argument would pass every test.

## Rejected

- No other gaps among the spawn sites: the arbiter, driver, detached card fixer, dobby describe and tidy, intake, operator and sampler sessions are not a row's producer, perch or fixer. The probe-only specs (`weaverengine/resume.go:166`, the bouncer's `awaitLiveJudge` and `awaitLiveSeed`, `driftengine/verify.go:644`, `burlerengine/resume.go:43`) launch nothing, so an empty `RowName` there records nothing.
- `MasterRow` read after a reset, a re-entry or an old state: Run saves it right after each Master spawn and before `FindRun`. recover-batch, fix-plan and fix-verify read it from that state. An older state reads as empty and falls back to the role, and the `omitempty` key keeps `PATTERN-tolerant-records`. No defect.
- `BouncerConfig.Name`, the burler `opts.RowName` and the multi-LLM `p.name` hold `row.Name` at every production builder (`entries_bouncer.go:326`, `entries_burler.go:190,318`, `entries_multillm.go:104`, the `NewMultiLLMProducerSourced` callers, `entries_drift.go:127,199`). No wrong kind recorded.
- The `sessionKind` order and its docs match the entry: row name, then the role (`orch` for an orch, since `OpenLaunch` passes no row), then the config role. The `--kind` help, `claudeengine/doc.go:167`, `ledgerEntry.Kind` and `claude-accounts.md` already say this and hold.
- The `multillm_test.go` change tightens the assertion and loosens nothing.
- Merge danger `two-way` / `accounts`: the one record change is an `omitempty` JSON key in webster's state, which tolerant readers ignore. The other effect is a change to the kind values the ledger groups by, and no format another binary parses changes. The call holds.
