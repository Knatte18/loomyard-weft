---
round: 1
focus:
  - "internal/landingshed/finalize_preverify.go, finalize.go: does a pre-verify pass land under the lock only when the task head and the parent head both equal the gated pair, with no path that skips the locked gate on a stale or partly read pair (preVerifiedStands, checkGate's mergedUpToDate shortcut, fz.preVerified reset on each pass)?"
  - "internal/landingshed/finalize.go: after the pre-verify's fixer changes the task branch (again=true), is the pre-verified state cleared and the passes rerun from the lock-free merge, with no loop that gates endlessly or leaves the queue entry's failed outcome wrong?"
  - "internal/landingshed/finalize.go, finalize_dirtyparent.go: is the move of the dirty-parent refusal a pure move, with behavior and wording unchanged?"
  - "internal/gateslot/*, cmd/lymfarm/main.go, internal/gatecli/farmssh.go, pair.go, internal/farmwire/pairing.go, internal/farmserve/serve.go: does gate.farm.slots reach the server's probe and serve modes through the start script, with 0 keeping farmserve.DefaultSlots, and is every user of the removed -test-slots flag moved to -slots, including the docs and the template?"
  - "docs/gate-farm.md, docs/overview.md, pattern/PATTERN-landing.md, internal/landingshed/doc.go: do the docs and pattern entries match the behavior the diff lands, and do they avoid naming the tooling that wrote the change?"
  - "internal/landingshed/finalize_preverify_test.go, internal/gateslot/config_test.go: do the new tests follow the test-economy rules, and is the one behavior that guards run state, landing on a pre-verified pass, pinned by a test?"
---

Round 1 focus, set from the diff stat, both commit messages and the board entry under `## Goal`.
The record's other sections are empty, so the entry's three Idea bullets are the measuring stick.
