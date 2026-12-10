```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each thing the diff changes, I found what calls, reads, asserts or documents it, and checked whether the diff left any of it wrong.

**Per change, the set found, covered or not**

1. **`mailBatched` signature, `(ctx, wait agentWait)` → `(ctx, run string, held batchedNotice)`.** Callers are `releaseWaits` (`wait.go:173`) and `handOnQuestion` (`answerer.go:441`). Both are updated, and there are no other callers (grep over `internal`, `cmd`). Covered.
2. **`endWait` now clears `Held` on every answerer entry of the sender.**
   - Callers are `forwardPost` (`mailbox.go:145`) and `batchHeldNotice` (`wait.go:116`), with no others.
   - Their doc comments are updated (`mailbox.go:120-125`, `wait.go:90-97`), as is `doc.go`'s "drops every notice of the agent batched".
   - Covered.
3. **New relay-record key `answerers.<id>.held` (`answererEntry.Held`).**
   - The relay record is read and written only inside `internal/autonomyengine`. It goes through `state.ReadJSON` and `state.UpdateJSON` (`relay.go:79-97`), so it stays tolerant and the key is `omitempty`.
   - No reader outside the package: `lymdirs/dirs.go:123` only names the path.
   - The `relayRecord.Answerers` comment (`relay.go:53`) still holds.
   - Covered.
4. **New batching while an answerer works, and the `batchHeldNotice` / `handOnQuestion` behaviour.**
   - Covered in code: `doc.go:125-128`, `mailbox.go` `forwardPost` doc, the `wait.go` header, and the `answerer.go` `Held`, `relayAnswer` and `handOnQuestion` comments are updated. `answerer_test.go` asserts the behaviour and its file header is updated.
   - Not covered: `docs/overview.md:2347-2351` (see the finding below).
5. **New hub-event "why" text, "an answerer works on its question #%d".** The event's text is not parsed anywhere: `reportengine/digest.go:202` reads only `DeliveryBatched`, which is unchanged. Covered.
6. **New test helpers `postHeldNotice` and `lineOpening` (`module_test.go`).** `module_quiet_test.go:72` now uses `postHeldNotice` in place of the inline notice, with the same text. `forwardOf` delegates to `lineOpening`. Covered.
7. **Repository rules.**
   - `PATTERN-autonomy-module`: the held notice at hand-on still goes to the orch only through the module's `dispatch`. Holds.
   - `PATTERN-autonomy-table`: the level gate asks `stopclass.Decide`, with no level comparison. Holds.
   - `PATTERN-tolerant-records`: holds (change 3).
   - `PATTERN-file-length`: both files are well under 1000 lines. Holds.
   - Declared PATTERN changes: none declared, none due.
   - Stencil wording: no stencil changed.
8. **Commit message.** It carries no `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed. The `Root-Cause:` trailer names the defect the diff removes: batching keyed only on waits, so `forwardPost` dispatched the notice. Covered.

**Findings**

- **MEDIUM, consistency, `docs/overview.md:2347-2351`.** The overview's autonomy section still says held-turn notices are batched only for an agent the module relayed an answer to.
  - It never says that a held-turn notice is now held back while an answerer works on the agent's question, and that it goes to the orch only on hand-on.
  - It doesn't say a relayed answer, or an answerer ended with no hand-on, drops that notice.
  - So the user-facing description of what reaches the orch misses this diff's change.
  - The answerer passage at `docs/overview.md:2375-2392` doesn't mention the notice either.
  - Evidence: `docs/overview.md:2347-2351` and `2375-2392`, read against `doc.go:125-128` in the diff.
  - Fix: add one or two sentences to that section, either after line 2351 or in the answerer passage.

No throwaway repositories created.

Tool calls:
1. Grepped for callers of `mailBatched`, `endWait`, `answeredQuestionOf` and `batchHeldNotice`, and for files naming held-turn notices. My context had no package-external search.
2. Grepped the candidate files and docs for batching statements, to find which ones describe this behaviour.
3. Grepped `docs/overview.md` and `shuttleengine/hold.go` for held-turn and answerer passages, to place the overview's description.
4. Read `docs/overview.md:2340-2394`, the autonomy section the diff's behaviour falls under, which was not in my context.
5. Grepped `CLAUDE.md` and `PATTERN.md` for rules about the overview, and `internal` for readers of the relay record outside the package.
