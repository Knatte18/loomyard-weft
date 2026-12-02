---
verdict: APPROVED
prior:
  - id: F1
    status: open
    answer: "The three named sites are fixed, but one more row-spawned session, the Sampler-Session row's interactive agent, still leaves RowName unset, so the finding's defect stands and is carried with that site."
  - id: F2
    status: resolved
    answer: "Commit 3c899dbd8 carries the Root-Cause trailer the fix asked for, naming the missing row name on shuttleengine.Spec."
  - id: F3
    status: resolved
    answer: "statusline_test.go is gone, and TestPrepare_ExportsTheResolvedAccount's ARowNameIsTheStatusLineKindAheadOfTheRole row launches RowName Darn-Write with Role darn and asserts --kind 'Darn-Write', which fails if sessionKind stops preferring the row name."
findings:
  - id: F1
    carries: F1
    severity: MEDIUM
    class: design
    location: internal/landingshed/prsession.go#sessionSpec
    summary: "One session a recipe row spawns still leaves RowName unset and records its role: the Sampler-Session row's interactive agent, started in internal/loomshed/samplersession.go ensureSession from samplerengine.SessionSpec, which sets Role sampler and no RowName; the change description lists it neither among the sessions that fill the row name nor among those that keep their role"
    fix: "Fix site outside the carried location: internal/loomshed/samplersession.go, func (r *samplerRun) ensureSession. After `spec.ResumeSessionID = rec.SessionID` and before `r.deps.Sessions.StartSession(spec)`, add `spec.RowName = r.name`. r.name is the producer's name, which internal/shedrecipe/entries_samplersession.go:55 sets to row.Name through loomshed.NewSamplerSession, so it is the Sampler-Session row's name; samplerengine.SessionSpec stays row-agnostic. Then in _lym/landing/summary.md, under \"The row name is filled where a run spawns a session\", add a bullet that the Sampler-Session row's interactive agent takes its row name. In the same file, replace the sentence \"A table test in `claudeengine/statusline_test.go` pins that order.\" with one saying a row of TestPrepare_ExportsTheResolvedAccount in claudeengine/accountenv_test.go pins that a launch with both a row name and a role records the row name, since statusline_test.go no longer exists."
---

### [MEDIUM] The Sampler-Session row's agent still records its role as its kind

**Location:** `internal/landingshed/prsession.go#sessionSpec` (carried); the fix site is `internal/loomshed/samplersession.go` `ensureSession`.

**Issue:** Round 1's three sites now carry the row name: `sessionSpec` sets `RowName: p.name`, `newResolver` passes `finalizeName`, `parentAlignName` and the Dependency-Await row's `row.Name` into `mergeresolve.Deps.RowName`, and `reflectFriction` passes `loomshed.NameFrictionReflect`.
Sweeping every non-test `shuttleengine.Spec{`, `gatefixer.Spec{` and `seatengine.Table` run site turned up one more row-spawned session.
The Sampler-Session row (`loomshed.NameSamplerSession`) starts its interactive agent with the spec `samplerengine.SessionSpec` builds, and that spec sets `Role: Role` and no `RowName`; `ensureSession` passes it to `StartSession` unchanged.
The board entry asks for the row name wherever a run spawns a producer, naming the loom adapters, so this session's usage still lands under `sampler` instead of `Sampler-Session`.
The change description puts the sampler in neither of its lists.
Its claim that a table test in `claudeengine/statusline_test.go` pins the kind order is also stale since F3's fix deleted that file; the fix folds that correction into the same summary edit.

The other spawn sites that leave `RowName` empty are not row-spawned and need nothing: the loom driver (`loomcli/driverspec.go`), the orch, `shuttle` sessions, dobby's describe, tidy and intake sessions, the detached gate's card fixer, and the arbiter, which the change description keeps on its role and the board entry's list does not name.
Drift's judge runs through `NewMultiLLMProducerSourced(p.name, …)`, so it takes the row name from the multi-LLM producer.

## Rejected

- The tackler's `spec.RowName = c.status.CurrentProducer` is the row the driver stopped on, as the board entry asks.
- Webster's `masterRow` state field is `omitempty` and written through `SaveState`, so an older binary reading the state ignores it; the `two-way` door holds.
- Focus entry 2: the Prepare row pins the row-name branch through the public surface, and no per-helper test of `sessionKind` remains.
