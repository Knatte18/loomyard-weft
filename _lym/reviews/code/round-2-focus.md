---
round: 2
focus:
  - "internal/websterengine/rebaseline.go, rebaselineBatches: when a begun batch is kept and a tail card numbered below one of its cards is a dependency of that card, does rebaseline refuse with a card-set error whose way forward can be followed, for exact-ref and covering-ref edges alike? Compare the guard in internal/runplan/pending.go that uses batcher.UnmetDependency."
  - "internal/websterengine/rebaseline_test.go, TestRebaseline_CardSet: is a kept-to-tail dependency case covered, and does the test stay one broad table rather than a new per-case test?"
  - "contracts/specs/implementer-spec.md and docs/overview.md: do they describe the wide profile as a dag batchifier consistently with internal/batcher/template.yaml?"
---

Focus entries name places to look; the reviewer still reads the whole range.
