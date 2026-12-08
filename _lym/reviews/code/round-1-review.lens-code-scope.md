```yaml
lens: code-scope
outcome: reported
```

Lens code-scope: I traced the diff's changes to the board entry's `## Goal` points. The record has no `Added after Discussion` entries and the commit carries no `Pattern-Departure:` trailer.

**Decisions (the `## Goal` → `## Idea` bullets):**
- G1: one offer per draft task, never one per write; a later write updates the pending offer and sends nothing.
- G2: a draft is offered only after it stands as a draft for a quiet window with no board write on it.
- G3: every draft due at the same time goes into one forward that lists them.
- G4: look for the same pattern in run-watch, report and intake, and apply the same calm where it fits.

**Per change, the decision it traces to:**
- C1. `pendingOffer`, `offerQuietWindow`, `relayRecord.Pending` (`pending_offers`) and the wait bookkeeping in `offerDrafts` (`internal/autonomyengine/release.go:25-36`, `195-271`; `relay.go:58-59`) trace to G1 and G2.
- C2. `offer` takes the due units, leaves out the released ones and sends one item, naming a slug only for a lone unit (`release.go:273-320`). It traces to G3.
- C3. `dispatch` is split into `send`, and the batched offer passes a fixed `VerdictOrch` instruction (`module.go:126-177`, `release.go:314-316`). This is forced by G3: a batched item has no single slug whose level `dispatch` could read.
- C4. The draft-offer kind stencil now describes one line per draft, each taken on its own (`contracts/stencils/autonomy/autonomy-kind-draft-offer.md:1-4`). This is forced by G3.
- C5. Doc updates in `doc.go:55-65`, the `mailbox.go` Tick comment and the `offerDrafts(now)` call (`mailbox.go:24,40`), and `docs/overview.md:2342-2346`. These are forced by C1 and C2, since the old text went stale.
- C6. `export_test.go` exposes `OfferQuietWindow`; `release_test.go` drives the window and the batching; `module_quiet_test.go` ticks one window back. These are forced by C1 and C2.

**Per decision, the changes that build it:**
- G1: C1. Before the first mail, a later write replaces the pending fingerprint and restarts `Since` without mailing (`release.go:236-243`). After a draft is offered, a write re-offers it once a fresh window passes. The base code already re-offered changed drafts, and the stencil's hold rule depends on that ("The module offers it again only once the entry changes", `autonomy-kind-draft-offer.md:12`). G1's "updates the pending offer" reads as the pre-mail case, so this is no deviation.
- G2: C1. The window is measured on fingerprint changes across ticks (`release.go:241`). The fingerprint covers each entry's whole marshalled `Task` (`release.go:324-338`), so any write to an entry the unit names restarts it.
- G3: C2, with C3 and C4 supporting it.
- G4: no diff hunk. The look is recorded in the change description's Design decisions (`_lym/landing/summary.md:30-34`), which concludes that no other kind fits. Because G4 asks for calm only "where it fits", a no-change outcome is not a scope gap. Whether that conclusion holds is the handler's focus item, not this lens.

**Findings:** none. Every change traces to a goal point or is forced by one, and every goal point is built by a change or, for G4, by the recorded look.

Tool calls: none; the inherited context held the record, the board entry, the diff pieces and the change description. I created no throwaway repositories.
