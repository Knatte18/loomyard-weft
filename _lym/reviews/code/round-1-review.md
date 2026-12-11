---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    location: internal/tenderengine/resume.go:126
    summary: Resume's doc still promises a refused bolt-hold slug has nothing cleared, but the new in-lock refusal runs after req.Clear has cleared and pushed the run's pause intent
    fix: "In the doc comment of `Resume` in internal/tenderengine/resume.go, replace the line `// It refuses a slug whose own entry is a bolt-hold one, with nothing lifted or cleared.` with `// It refuses a slug whose own entry is a bolt-hold one, with nothing lifted,` and a next line `// and with nothing cleared unless the hold came to stand only after Clear ran.` Change no code."
    origin: lens:code-correctness
---

### [LOW] Resume's doc overstates the slug refusal's no-clear guarantee

**Location:** `internal/tenderengine/resume.go:126`

**Issue:** The diff adds a second bolt-hold refusal inside the locked `liftEntries` update (`resume.go:164-168`), which runs after `req.Clear` (`resume.go:158-162`).
When the hold reads as not standing at the pre-check and as standing under the lock, the slug is refused after `Clear` cleared, committed and pushed the run's pause intent (`internal/tendercli/runintents.go:77-81`).
The function doc still says the refusal comes "with nothing lifted or cleared".
The diff's own inline comment (`resume.go:148`) and the change description admit the window; only the contract line was left behind.
The state left is benign: the bolt-hold entry stays live, the dobby keeps it while the hold stands and lifts it, or turns it into a hold, once the hold clears, and a retry meets the same refusal.
`doc.go:56-57` says only that the slug is refused and makes no no-clear claim, so it stays accurate.
Lens code-affected-set raised this at MEDIUM; it is kept at LOW because the code and the resulting state are correct and only the comment is wrong.

## Focus answers

- Clear before the in-lock refusal: settled as F1. The doc line contradicts the code in the race window; the state the refusal leaves (intent cleared, bolt-hold entry live, nothing lifted) is handled by the dobby's `SyncBoltHold` and by a retry, so it is not a code defect.
- Unpulled in-lock read: the dobby's `syncBoltHoldEntries` (`internal/beamcli/dobbydeps.go:294-317`) reads `boardengine.ReadOwners` from the local Bolt with no pull before it writes bolt-hold entries through `SyncBoltHold`, which takes the same record lock. Any bolt-hold entry the resume's locked update sees was written from a hold already in the local Bolt, so the in-lock local read sees that hold unless it has since cleared, in which case lifting is correct. No remaining path acts on an out-of-lock hold snapshot: the pre-check's result only refuses early, and the lift uses the in-lock read alone.
- `PullBolt` coverage: `tendercli.HubDeps` (`internal/tendercli/deps.go:139-140`) is the only builder that sets `BoltHold`, and it sets `PullBolt` too. `boltHoldState` has no other caller, so no caller lost a pull.
- Scope: the `PullBolt` seam is forced by the one-line fix, since the old `BoltHold` seam pulled from the network and would otherwise run under the pause record lock that pauses, revives and creel delivery claims take. The double hold read for a slug keeps the no-clear guarantee for every case but the race window. The doc edits follow from both. None is unrequested scope.
- Tests: both new rows fail on the old code, which read the hold once before `Clear` and so lifted the entry `adoptLands` wrote. The hub row's `len(e.pushedPairs) != 0` checks that the held pair `p2` is not pushed, which a lift of its entry would have done; that matches its name. Asserting what `Clear` did in the slug row would pin the window F1 documents, not a behaviour a caller relies on, so it is not asked for.
- Commit messages: see Rejected.

## Rejected

- Lens code-correctness finding 2 and lens code-affected-set finding 2 (the in-lock refusal reaches the caller prefixed `update pause record <path>: `): the existing in-lock "has no pause of its own" refusal reaches the caller the same way, both forms carry the way forward PATTERN-refusal-way-forward asks for, and the CLI prints the error whole.
- Lens code-affected-set finding 3 (the `fix:` subject of commit `edb37895`): the subject describes the test narrowing it makes, no rubric rule governs subject prefixes, and the fixer cannot rewrite a commit, since amend is refused; a later commit changes nothing about it.
