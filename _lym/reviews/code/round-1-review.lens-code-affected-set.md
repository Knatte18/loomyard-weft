```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I traced what the cursor-move commit `a2e8f763` forces outside the lines it touches.

**Per change, the set found:**

1. **`w.cursor = next` now runs after the readingChanged save in `tick`; the restart path no longer moves the cursor.**
   - Readers of `w.cursor` in `watcher.go`: `toIdle` (LastInjectionOffset, :873), `enter` (:892), `tickIdle` (:1028). Covered: all run after the new assignment at :375.
   - Readers in `watcher_reload.go` (:90, :131): covered for the same reason, since they are reached from the phase switch after :375.
   - `initCursor` and `resetForOtherStrand` set the cursor before the events read: unaffected.
   - Readers outside the package: none. The cursor lives only in memory.
   - `restartOnTurnEnd` callers: `tick` only. The followed and dropped outcomes are re-bound by `initCursor` or end through `strandNotLive`.
   - Doc text describing the cursor: the comment on `phaseEvents` (:201) still holds. `doc.go` makes no ordering claim.
   - Research study `docs/research/bug-hunt-sessions.md`: lists `orch-usage-limit-lost-on-save` as a filed fault at :55. Its preamble outcome (:8-11) and its index entry in `docs/research/README.md` (:65) still list this fault as not yet acted on. **Not covered** (finding 1).
2. **New test `TestWatcher_UsageLimitSurvivesAFailedSaveOfTheTickThatReadIt` using `permkit`.**
   - PATTERN-test-isolation says a read-only directory goes through `permkit.Chmod`: covered.
   - PATTERN-test-speed's single `tiergate.Require(t, 0)` and `t.Parallel()`: covered.
   - The file-header doc of `watcher_usagelimit_test.go` (:1) already covers usage-limit behaviour: covered.
3. **`watcher.go` line count.** The diff is net zero lines, so the PATTERN-file-length ratchet's "may only shrink" holds. The ratchet test decides this mechanically.
4. **Commit message and departures.** No `Pattern-Departure:` or `Loosened-Check:` trailer is present. `Root-Cause:` names the defect at the changed line: covered.
5. **Declared PATTERN changes.** The directive declares none, so there is nothing to land.

**Findings:**

- **BLOCKING · design (PATTERN-research-preamble)** · `docs/research/bug-hunt-sessions.md:8` and `docs/research/README.md:65`
  - **Problem:** the diff fixes a fault this study filed, but leaves the study's preamble `outcome` and its index entry's Outcome line unchanged. Both still list only the eight earlier slugs as fixed and say the other filed faults are not yet acted on.
  - **Rule:** PATTERN-research-preamble (pattern/PATTERN-research-preamble.md, Rule bullet 6) requires a change that acts on a study to update the report's preamble and its index entry in the same change.
  - **Precedent:** the sibling fix at merge base `9194b2a7d` did exactly this, and its commit message says the `bug-hunt-sessions` research outcome was updated.
  - **Evidence:** docs/research/bug-hunt-sessions.md:7-11 and :55; docs/research/README.md:64-65.
  - **Fix:** add `orch-usage-limit-lost-on-save` to the fixed list in both outcomes. `status` stays `open`.

No throwaway repositories were created.

Tool calls:
1. grep for `cursor` in `doc.go` and `docs/`, for ratchet references to `watcher.go`, and for files assigning `w.cursor`: the manifest held no docs, ratchet or `watcher_reload.go` uses.
2. sed of the `bug-hunt-sessions.md` preamble and fault row, its index reference, and the `watcher_reload.go` cursor lines: the first grep surfaced the study, which the manifest lacked.
3. cat of `pattern/PATTERN-research-preamble.md`, the README header and the study's git log: needed the rule text and the history of its updates.
4. sed of the index entry's Outcome line and git show of `9194b2a7d` on docs/research: confirmed the index outcome text and the sibling-fix precedent.
