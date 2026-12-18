---
verdict: BLOCKING
prior:
  - id: F1
    status: open
    answer: "The arbiter's ruling arbiter-r1-3b030a lets the landed wording stand, but asks for a commit whose body ends with the named Pattern-Departure trailer, and for the change description to state the departure. No commit of 8e23250..HEAD carries a Pattern-Departure trailer (git log trailers show only the two Loosened-Check lines on 7147f22c7), and _lym/landing/summary.md states no departure. Carried as F1, narrowed to what the ruling leaves to build."
  - id: F2
    status: resolved
    answer: "9859244be deletes the writeConfigFile call. hubforge.SeedConfig (internal/hubforge/seed.go:65-82) commits beam.yaml with account: A and task_account: B into the prime records before hubforge.AddPair forks recordsMarkedPair, so MarkBeam now runs on the forked keys. A MarkBeam that dropped nothing leaves OwnAccountFile non-empty, and the assertion at recordsfamily_beam_test.go:67-71 fails."
  - id: F3
    status: open
    answer: "The arbiter's ruling arbiter-r1-49570e asks to restore \"and dobby\" in PATTERN-hub-events and its background's opening line, and to make the room by replacing \"through exported verbs\" with \"via exported verbs\" in the PATTERN-loom-core line and its background. Neither is done: PATTERN.md:52 and pattern/PATTERN-hub-events.md:3 still read \"from each verb's choke point;\", and PATTERN.md:45 still reads \"through exported verbs\". The ruling's premise holds: PATTERN.md measures 15,558 bytes, and +10 -4 gives 15,564, at the HeadroomBytes line. Carried as F2 of this round."
  - id: F4
    status: resolved
    answer: "7147f22c7 restores RecordsCherryPickInProgressCommitsTheTransition (recordsfamily_pairhub_test.go:192-221) and ArchiveRenameCommitsAdditionAndDeletion. The two steps it drops instead carry Loosened-Check trailers with the measured cause, 717 git calls over the 700 bar, as D10 asks a family over its bar to do; the change description's To check by hand names both."
  - id: F5
    status: resolved
    answer: TestPusherDeps_BoardPushCommitsTheBoardWrite now calls t.Parallel() after tiergate.Require, and the file header no longer says serially.
  - id: F6
    status: resolved
    answer: parkwait.go's pauseBeforeRetry doc and start.go's mustUseLLMDriverArm doc no longer name another symbol.
  - id: F7
    status: resolved
    answer: recordsfamily_serial_test.go's doc line and the rows field comment now name the table's rows.
findings:
  - id: F1
    carries: F1
    severity: BLOCKING
    class: design
    location: PATTERN.md:45
    summary: The landed PATTERN-loom-core line departs from the declared text, and no commit of the range carries the Pattern-Departure trailer the arbiter's ruling asks for, nor does the change description state the departure.
    fix: "Per the ruling arbiter-r1-3b030a (\"The fixer makes a commit whose body ends with the trailer ... The change description states the same departure.\"), make the 4-byte cut F2 names in the same commit, and end that commit's body with this trailer, word for word: \"Pattern-Departure: PATTERN-loom-core — the overview line is a shorter wording of the declared text (it drops 'on shared hub templates', which the background states, and says 'a core rule' for 'a core row's rule'), because the declared text takes PATTERN.md past the 15,564-byte headroom line\". Never amend an earlier commit. In _lym/landing/summary.md, under **PATTERN.**, add one bullet line stating the same departure: the PATTERN-loom-core overview line is a shorter wording of the declared text, dropping 'on shared hub templates', which the background states, and saying 'a core rule' for 'a core row's rule', because the declared text takes PATTERN.md past its 15,564-byte headroom line."
  - id: F2
    carries: F3
    severity: MEDIUM
    class: consistency
    location: PATTERN.md:52
    summary: "PATTERN-hub-events still drops \"and dobby\" in PATTERN.md and in pattern/PATTERN-hub-events.md:3, against the arbiter's ruling, and the PATTERN-loom-core line still reads \"through exported verbs\", so the ruling's 4-byte room is not made."
    fix: "Per the ruling arbiter-r1-49570e (\"Revert the drop of 'and dobby' in PATTERN-hub-events ... by replacing 'tested by broad flows through exported verbs' with 'tested by broad flows via exported verbs'\"): at PATTERN.md:52 and pattern/PATTERN-hub-events.md:3, replace \"from each verb's choke point;\" with \"from each verb's choke point and dobby;\". At PATTERN.md:45 and pattern/PATTERN-loom-core.md:3, replace \"tested by broad flows through exported verbs\" with \"tested by broad flows via exported verbs\". Check that PATTERN.md then measures at most 15,564 bytes (wc -c; it is 15,558 now, so 15,564 after). In _lym/landing/summary.md, rewrite the two lines that open \"To keep `PATTERN.md` under its headroom line, four entries\" and \"The detail they drop already stands\" to name three entries, `PATTERN-tent-git-writes`, `PATTERN-shuttle-provider-seam` and `PATTERN-strand-broker`, as the room made for D11's line under the headroom line, and drop the clause about `PATTERN-hub-events`. The commit message of this change names the same three kept rewrites as that room; it may be the commit F1 asks for."
---

### [BLOCKING] PATTERN-loom-core departure has no trailer and no description line

**Location:** `PATTERN.md:45`
**Issue:** The declared text of `PATTERN-loom-core` is not what landed. The arbiter ruled the landed wording may stand, on two conditions the range does not meet: a commit body ending with the named `Pattern-Departure:` trailer, and the change description stating the departure. `git log` over `8e23250..HEAD` shows no `Pattern-Departure:` trailer, and `_lym/landing/summary.md` says nothing of the departure. Without the trailer, the declared entry stands unlanded under the rubric's declared-PATTERN-changes check.

### [MEDIUM] The hub-events revert and the loom-core 4-byte cut are not made

**Location:** `PATTERN.md:52`
**Issue:** The arbiter's F3 ruling keeps three of the four rewrites and reverts the fourth. The tree still drops "and dobby" from `PATTERN-hub-events`, in `PATTERN.md:52` and `pattern/PATTERN-hub-events.md:3`. The background's body still has dobby recording events, so the overview line understates its background. The room the ruling names, "through" → "via" in the `PATTERN-loom-core` line and its background's opening line, is not made either. The change description still lists four rewritten entries, `PATTERN-hub-events` among them.

## Focus departures

None. Each focus item was driven:

- PATTERN-loom-core text: not the declared text, and no `Pattern-Departure:` trailer is in the range (F1).
- The four rewritten entries: the three the ruling keeps stand. The hub-events drop of dobby is not reverted (F2).
- `MarkBeamDropsTheAccountsTheBeamForkedWith`: runs on the forked beam.yaml, which holds both account keys from `hubforge.SeedConfig`'s commit before `AddPair`. Not a defect.
- `recordsCommitStatusSeamSteps`: the cherry-pick step and the review round's archive rename step are back and pinned. The two steps dropped in their place carry `Loosened-Check:` trailers with the measured 717 over the 700 bar. Not a defect.
