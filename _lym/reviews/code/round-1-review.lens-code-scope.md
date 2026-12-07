```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's goal points in the decision record, then checked that every goal point is built.

**Decisions** (the record has no `Added after Discussion` entries):
- **G1**: the release pass writes no release. It mails the orch each releasable draft task with what the task waits on, and the orch releases it or leaves it.
- **G2**: a draft the orch leaves is offered again only once its entry changes.
- **G3**: the orch's autonomy rules allow a release only when the body records no operator hold, and say what counts as a hold: an Operator decision passage, a wait on the farm or another machine, or a disabled tool.
- **G4**: triage at full still makes draft tasks, and those reach the orch through the same mail.

**Changes, each with the decision it traces to:**
- **C1, offer pass replaces the release pass** → G1. Files: `internal/autonomyengine/release.go` (`planOffers`, `offerDrafts`, `offer`, `offerLine`; `releasedAhead`, `release`, `dropRelease`, `releasedLine` and `releaseWhy` removed), `item.go` (`KindDraftOffer` mapped to `ActionReleaseDraft`), `mailbox.go` (the Tick step), and `module.go` (`refusedReleases` removed). Dropping the module's own `depends_on` write is forced by G1: the old code wrote it only as part of a release, and the offer line now carries the waits instead.
- **C2, `relayRecord.Offered` and `offerFingerprint`, pruning the entries no longer standing** → G2.
- **C3, new stencil `contracts/stencils/autonomy/autonomy-kind-draft-offer.md`, registered in `contracts/stencils/stencils.go`** → G3, and G1's "the orch releases it or leaves it". The `contracts/orchrole/orch-role.md` text stays unchanged, which is right: lines 66-68 already make the module's instruction the rule for module mail, and the autonomy-module PATTERN keeps the orch prompt the same at every level.
- **C4, settlement-table row `release-draft`, full verdict moved from `lym` to `orch`** (`internal/stopclass/actions.go`, `stopclass_test.go`, and the rendered row in `docs/overview.md`). This is forced by G1: under the autonomy-table PATTERN only the table decides who takes the action, so the module could stop releasing only if this row changed.
- **C5, triage wording** → G4, and forced by G1 making the old "lym releases" text stale. Files: `contracts/orchrole/role-triage.md`, `autonomy-kind-triage.md`, `beam-template-triage-agent.md`, `internal/dobbyengine/triage.go` (`sweepLine`, `triageLine`), `dobbyengine/doc.go`, and the substring assertions in `intake_test.go` and `triageagent_test.go`.
- **C6, `internal/heddleengine/board-policy.md`** → G3 (it states the hold rule) and forced as stale text.
- **C7, the `docs/overview.md` autonomy and board sections** → forced as stale docs; the new prose also restates G2 and G4.
- **C8, doc comments**: `autonomyengine/doc.go`, the `Deps.Board` and `Deps.Beam` comments in `module.go`, and the `ActionReleaseDraft` comment → forced.
- **C9, tests**: `release_test.go` rewritten and the `item_test.go` row → forced tests of C1 to C4.

**Each decision, with the changes that build it:**
- G1: C1, C3, C4.
- G2: C2.
- G3: C3, C6.
- G4: C5. No code is needed beyond C1: triage drafts are ordinary draft tasks that `planOffers` already covers, as `release.go:64-95` shows.

**Findings**: none. Every change traces to a goal point or is forced by one, and every goal point is built. No commit in the range carries a `Pattern-Departure:` trailer, and none is needed.

Tool calls:
1. Listed `contracts/orchrole/` and grepped it for autonomy and draft mentions: my context lacked the orch role files, to check whether an orch autonomy-rules file also needed G3's wording.
2. Grepped `orch-role.md` for autonomy and draft: to find where the role describes the module's mail.
3. Read `orch-role.md:64-108`: to confirm that the role defers to the module's instruction and so needs no change for G3.

I created no throwaway repository.
