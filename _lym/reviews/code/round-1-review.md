---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/relayengine/answerer_test.go#decisionAdds
    summary: The new decisionAdds stand-in hand-writes the output envelope of `lym loom decision add`, the loomcli module's output, which PATTERN-test-stand-ins forbids a change to add
    fix: "Remove the `decisionAdds` type and the two decide blocks' use of it from `internal/relayengine/answerer_test.go`. Pin the decide flow over the real verb instead: either wire `w.verb` to a wrapper that records each call's arguments and passes it to the real `lym loom decision add` run in process over a run whose decision record the test builds through the repository's own code (the rule admits a wrapper that records calls and passes each to the real module), or move the decide flow test to `internal/beamcli`, where `dobbyRelay` fills `Verb` with `runLymVerbAs`, and drive it there over a hubforge hub. Unverified: that the relay test's fixture can host a run whose `decision add` commits (its board stand-in `boardNotes` suggests it builds no real run), and that a beamcli test can run the lym binary as a child within its tier; I read neither fixture. A refusal case needs the real verb's refusal, provoked through the state it reads, such as a run standing at Discussion-Write."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-correctness
    location: internal/loomcli/decisionlabels.go#answererCallerRefusal
    summary: When the beam chain does not read, the answerer-label refusal reuses decisionParentUnresolved, whose way forward says the operator's unnamed shell may still run the verb, a call the same function refuses
    fix: "In `answererCallerRefusal`, on an `orchChain` error return a refusal of its own instead of `decisionParentUnresolved`, such as `fmt.Sprintf(\"the caller %q passes the answerer label, but the run's beam chain could not be read (%s); way forward: retry the call, or have the run's parent pass --by parent\", deps.strandName, err)`, and add a row to `TestDecisionVerb_Refusals` in `internal/loomcli/decision_test.go` with `in.by = \"answerer\"`, a relay strand name and a fake chain error, asserting the new way forward."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/relayengine/decision.go#recordDecision
    summary: Every Verb error is handed on as a decision lym did not record, including a child that ended with no envelope after it may have committed, so the orch can be told no record exists when one does
    fix: "In `addDecision`, tell a refusal from an unknown outcome: return a refusal only for an envelope with `OK` false, naming `added.Error` (or `the verb refused with no cause` when it is empty), and wrap any error `m.deps.Verb` returns as an unknown outcome. In `recordDecision`, word the hand-on of an unknown outcome so the orch checks the record first, such as `lym's decision add ended without an answer (%v), so the record may already hold the answerer's decision %q: %s`, and keep the current wording for a refusal."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/specs/loom-run-calls-spec.md:51
    summary: The spec still says only `--by arbiter` is restricted, while `--by answerer` is now restricted to the run relay of an orch on the run's beam chain
    fix: "Change the line to read: `--by` is an unverified label, since only `--by arbiter` and `--by answerer` are restricted."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1559
    summary: The red-first paragraph still names only the parent as recording the `No test seam` entry that lifts the gate, though the run relay's answerer entry now lifts it too
    fix: "Change `unless the parent recorded an added decision titled` to `unless the parent or the run relay's answerer recorded an added decision titled`, leaving the rest of the line as it is."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shedrecipe/doc.go:86
    summary: The package doc says the parent may record `No test seam`, leaving out the run relay's answerer, which the discussion spec now names beside the parent
    fix: "Change the line's opening `// The parent may instead record` to `// The parent, or the run relay's answerer, may instead record`, leaving the rest of the line as it is."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-run-relay.md:14
    summary: The new sentence sits between the sentence on the relay line and the one opening That line names a forward file, so That line now reads as pointing at the batched-report sentence
    fix: "Move the two added lines (`A decision its answerer settles ...` and `and the orch reads it in the batched report, with no wake.`) to follow `A second path to the orch gives the orch the same item twice, or with a different disposition.`"
  - id: F8
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:724
    summary: The blast radius `relay` names less than the diff can break, since the diff also changes the caller rule of `lym loom decision add`, the arbiter label's check included
    fix: "Change the line to `**Blast radius:** loom`."
---

### [BLOCKING] A new stand-in for the loomcli verb's output

**Location:** `internal/relayengine/answerer_test.go#decisionAdds`

**Issue:** `decisionAdds.run` answers `loom decision add` with an envelope it writes by hand (`{"ok": ...}` plus `error`), the output of `internal/loomcli`.
PATTERN-test-stand-ins says a test never hand-writes another module's output, and its Standing fakes section says no change adds a stand-in the rule forbids.
`boardNotes` in `held_test.go` is a standing fake, and gives no license for a new one.
The test therefore keeps passing if the verb's envelope or refusal changes.

### [MEDIUM] Chain-read refusal of the answerer label names a way forward that fails

**Location:** `internal/loomcli/decisionlabels.go#answererCallerRefusal`

**Issue:** `answererCallerRefusal` returns `decisionParentUnresolved` (`decision.go:691`) when `deps.orchChain()` fails.
That text says the operator's own unnamed shell may still run the verb.
But the same function refuses an empty strand the answerer label (lines 34-36), so the refusal the relay hands on to the orch names a call that is refused.

### [LOW] A child with no envelope is reported as a decision lym did not record

**Location:** `internal/relayengine/decision.go#recordDecision`

**Issue:** `runLymVerbAs` (`internal/beamcli/lymchild.go:44-67`) returns "printed no envelope" for a child that timed out or was killed, and the child may have committed by then.
`recordDecision` hands every such error on as "lym did not record the answerer's decision".
The orch may then record the decision a second time.

### [LOW] Run-calls spec says only the arbiter label is restricted

**Location:** `contracts/specs/loom-run-calls-spec.md:51`

**Issue:** The spec says `` `--by` is an unverified label, since only `--by arbiter` is restricted ``, which `answererCallerRefusal` now makes false.

### [LOW] Overview's red-first paragraph names only the parent

**Location:** `docs/overview.md:1559`

**Issue:** The paragraph says the gate holds `unless the parent recorded an added decision titled No test seam`.
The gate matches on the title alone (`gateslot/redfirst.go:36`), and the diff's own discussion-spec line names the answerer's entry too.

### [LOW] shedrecipe doc names only the parent for No test seam

**Location:** `internal/shedrecipe/doc.go:86`

**Issue:** The doc says the parent may record the decision, while `contracts/specs/loom-discussion-spec.md:152` now names the parent or the run relay's answerer.

### [LOW] PATTERN-run-relay's "That line" now points at the wrong sentence

**Location:** `pattern/PATTERN-run-relay.md:14`

**Issue:** The new sentence is inserted before "That line names a forward file whose instruction carries the item's disposition", so the referent of "That line", the `[relay]` line, is two sentences back.

### [LOW] Blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md:724`

**Issue:** The diff rewrites `decisionCallerRefusal` and moves the arbiter's check into `decisionlabels.go`, so a fault there breaks decision calls of loom runs, not just the relay.

## Rejected

- code-correctness finding 3 (a `putAnswerer` failure after the verb succeeded records the decision twice): the change description names this window and its reason. Marking before the call would lose a decision instead. A failed write of the relay's own record is the narrowest failure, and no fix that closes it also keeps a decision from being lost.
- code-scope finding 1 (`--by answerer` also passes with `--from`, the PATTERN-change form, `--amends-plan` and `--drops-create`): only the run relay may pass the label, and the relay's code passes the plain form alone (`relayengine/decision.go:53-54`). The shared `--by` check adds no form the answer key forbids, and the `decisionVerb` doc sentence matches the code.
- code-scope finding 2 (the hand-on list names a view across runs but not machines): the list is unchanged from the base, the entry says "as now", and the new section hands on every decision outside its two cases.

## Focus departures

None. Each focus entry was driven:

- Caller identity: `runLymVerbAs` sets `LYM_STRAND_NAME` to the relay's sender, `relayengine.Sender` (`FormatScopedProgram(shortname, geom.Slug, RELAY)`). `DobbyGeometry` sets `geom.Slug` to the beam's worktree name, which `hubgeom.OrchChain` uses as the orch's slug segment. So `relayOfOrch` builds the same name for the prime's relay and for a beam's relay. Not a defect.
- Reach of the label: `decision replace` (`decision.go:1327`) and `decision rule` (`ruling.go:109`) refuse it. `--from` and the PATTERN-change form take it, a choice rejected above as a finding. The help and doc texts agree with the code.
- Readers of the entry label: the red-first gate matches on the title alone. F4, F5 and F6 record the stale texts.
- Record-then-answer: F3 covers the unknown-outcome report. A creel-refused reply after a record hands on with the decision text. A retried reply records nothing a second time. A `putAnswerer` failure is rejected above.
- Limits on `decide`: the stencil's two cases and its hand-on list match the entry's Change section. The answerer's read-only shell guard admits `git diff` (`shellguard/readonly.go:47`), so it can confirm a `No test seam` reason in the run's diff.
