---
round: 1
focus:
  - "internal/loomcli/arm.go: trace the real `lym loom` pre-run for fmt and lint-comments from the records sibling and from below the anchor, including a subpath anchor. Does any step before or after `arm` (cwd gate, run-id resolution, seed-presence check, wiring, config load) still refuse, read or write the wrong directory?"
  - "internal/loomcli/arm.go and fmtverb.go: how is `c.cwd` set and consumed for these verbs and for every other verb, and does a relative path given to `fmt` resolve against the caller's directory from each accepted location?"
  - "internal/loomcli: can `fmt` under `ResolveWithin` write anything but the caller-named files inside the code worktree (symlinked paths, paths through the records sibling or its links, arming side effects)? Check this against pattern/PATTERN-cwd-resolution.md as the diff leaves it."
  - "Scope against the board entry: from a records-sibling anchor, do both verbs now act on the code checkout, and does each of their refusals leave the agent knowing which directory or paths to use, including a relative code path typed from the sibling and a lint-comments run that fails or has findings?"
  - "internal/loomcli/armwithin_integration_test.go: does the test exercise the behaviour the change adds (the caller's directory for relative paths, a cwd below the anchor, the real command wiring), and does it break the old resolver as the change description claims?"
  - "Help text, doc.go, docs/overview.md, docs/shared-libs/lymcwd.md and _lym/landing/summary.md: check each claim about where the verbs run from, what the refusal and the clean answer name, and the merge danger call against the code."
---
