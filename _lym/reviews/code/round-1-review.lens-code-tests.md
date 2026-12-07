```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds or fixes, I named the test that would fail if it broke.

**Critical behaviour → the test that pins it**

- The module releases no draft at full autonomy. This is the fixed bug: a draft held by the operator was released. Pinned by `TestModule_OffersTheReleasableDraftTasksToTheOrchAtFull` (`internal/autonomyengine/release_test.go:119-121`): every draft must still be draft after three ticks.
- The module writes no `depends_on`. Pinned by the same test at `release_test.go:124-126`, but only for `blocked`. Enough, since one write path covers it.
- The release-draft row gives `orch` at full, so the offer gate opens only there. Pinned by `TestDecide_ActionRows` (`internal/stopclass/stopclass_test.go:147`). `TestDisposition_ByKindAndLevel` (`item_test.go:61-65`) pins the kind→row mapping for `KindDraftOffer`.
- An unchanged entry is offered once, not every tick. Pinned by the offered sequence at `release_test.go:148`: tick 2 repeats nothing.
- A changed entry is offered again. Pinned by `release_test.go:148`: `draft` comes a second time after `SetDeps`.
- A parked draft is not offered, and a project is offered only once every member qualifies. Pinned by `release_test.go:148` (`parked` never appears; `proj` comes only after `second` reads full) and by `release_test.go:155`.
- A draft in the bundled-fixes project is offered on its own. Pinned by `release_test.go:148` (`lone` at tick 1, `slow` later).
- The forward file carries the orch verdict, and a module-label wait names only tasks with a shared module label. Pinned by `release_test.go:151-153`, an exact substring that would fail if `typed` were listed.
- An offer that does not reach the orch stays out of the record and is retried. **No test.** Not critical: a lost offer leaves the draft a draft and corrupts nothing. No finding.
- An entry that stops qualifying is pruned from `Offered`. **No test.** Not critical. No finding.
- An offer leaves out a task that already waits on the offered task, a cycle. **No assertion.** See finding 1.

**Findings**

1. **MEDIUM** (class `consistency`), `internal/autonomyengine/release_test.go:68-70`. The fixture comment says "blocker runs and waits on blocked, so blocked is not told to wait on it", but no assertion checks that.
   - The forward file is read only for `draft` and `proj` (`release_test.go:151-157`). `blocked`'s offer could list `blocker` as a wait and the test would still pass.
   - The base test asserted the cycle exclusion: `blocked`, `member` and `after` released waiting on nothing. The diff drops that assertion with no `Loosened-Check:` trailer.
   - The exclusion code (`reaches`, `release.go:113`) is still in `planOffers` and is now untested.
   - Fix: assert that `forwards["blocked"]` names no module-label wait, or drop the fixture row and its comment.

2. **NIT** (class `consistency`), `internal/dobbyengine/intake_test.go:606` and `internal/dobbyengine/triageagent_test.go:353`. Both swap one substring check of the triage line's wording for another (`"draft offer"`). This assertion only follows a rewording and adds no behaviour coverage.
   - It existed before the change, and the diff only updates its text, so it is not a new prose assertion.
   - Recorded for completeness only; no fix asked.

No narrow tests were added that one broad test could hold. The diff replaces the old release test with one broad test and adds a row to existing table tests.

Tool calls:
- One `grep` of `release_test.go` for the `blocker`/`blocked` rows and the forward assertions, to get exact line numbers the diff piece did not give.

No throwaway repository was created.
