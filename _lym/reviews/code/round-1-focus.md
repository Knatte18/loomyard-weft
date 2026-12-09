---
round: 1
focus:
  - "internal/heddleengine/operator.go and store.go: does the operator layer read ~/.config/lym/heddle.json on Linux and the Windows equivalent, treat a missing file as empty, and write only through `lym heddle set --layer operator`?"
  - "internal/heddleengine/render.go and overview.go: does the operator layer render after shipped and before repository entries, and do list and overview show its entries with layer `operator`?"
  - "internal/heddleengine/condition.go and fabricengine/trackedfiles.go: is the glob match on tracked files correct (nested paths, `*.ipynb` at any depth, empty repository, git failure), and does a failed lookup fail safe rather than silently render or drop entries?"
  - "internal/heddleengine/shipped.json and shipped.go: does `lym-notebooks` carry the `*.ipynb` condition and stop rendering into a hub with no notebook?"
  - "internal/heddlecli/verbs.go and cli.go: do set and remove handle --layer operator and --when-tracks, reject invalid layer and glob input, and keep existing repository-layer behavior unchanged?"
  - "cmd/lym/passagereader.go, internal/shuttleengine/passages.go and the claude/codex engine edits: does the worktree-anchor narrowing of a session's passages change behavior for existing callers, and is the seam change within the decision record's scope?"
  - "internal/heddleengine/placement-rules.md: does it state each of the four placement rules from the record's Goal with every named carrier, and name no count, model or bound?"
  - "Test economy in condition_test.go, render_test.go, store_test.go and cli_integration_test.go: duplicated coverage, per-helper tests, tautological expectations, and any assertion that was widened or removed in a test that exists at the review base."
  - "Names of the tooling: do PATTERN.md, pattern/PATTERN-heddle-instructions.md, docs/overview.md, doc.go files and placement-rules.md name LoomYard, the board, a Sketch or a decision record as the writer rather than as their own subject?"
---

The decision record holds only the board entry under `## Goal`, so the entry is the measuring stick.
Focus entries name where to look; none pre-states a verdict.
