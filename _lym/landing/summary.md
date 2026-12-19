# hubreconcile: build one hub template for the package's tests

The `internal/hubreconcile` tests copied two hub templates: a hub with the pair `pair-a` for the walks over pairs, and a hub with no pair for the walks whose rules concern only the prime and the board.
The test binary built each template from scratch with a full clone and wiring.
Every test now copies the `pair-a` hub, so the binary builds one template.
The tests that copied the no-pair hub now also walk `pair-a`.
That pair holds the template's config, so the walk moves and commits nothing in it, and their assertions on the prime, the board, the mail and the stamp hold as before.

Measured on the same machine (septim), one run before and one after, over the package's tests at the level that runs every test on each change:

| | Before | After |
|---|---|---|
| Processes | 880 | 836 |
| Git calls | 880 | 836 |
| Top-level tests | 30 | 30 |

## Design decisions

- No tests were folded into shared flows.
  Every test copies a prebuilt template, and a copy starts one git process.
  So folding the tests of one hub into a flow saves about one process per test.
  The rest of the cost is the walks each test runs, and folding keeps every walk, since each one checks its own hub state.
  The one cost a fold could shed was the second template build.
- No rule a test checked was dropped, and no production code changed.
- User CPU time was 6.80 s before and 7.33 s after, one run each, so this change claims no CPU saving.

## Merge danger

**Door:** two-way
**Blast radius:** tests
