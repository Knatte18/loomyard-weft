---
round: 2
focus:
  - "internal/rustimpact/derive.go, keptPaths and its callers deriveFromWorkspace and DeriveChanges: which changed paths are dropped as tool output, and can a changed source file of a member, including one in a directory named like a tool path, end in an empty or too small scope, with a tier dir at the root or in a subdirectory?"
  - "internal/rustimpact/derive.go, Scope.Targets, with internal/rustimpact/workspace.go: does every selector word the tier receives name exactly one package that cargo accepts, including when a member shares its name with another package of the resolved graph, and do internal/rustimpact/doc.go and docs/rust-hub.md state the words and the remaining bounds as the code has them?"
  - "internal/rustimpact/workspace.go, parseMetadata, with owner and DeriveChanges in internal/rustimpact/derive.go: are every dependent and the real owner of a changed file selected, for dependencies redirected by [patch] and for target sources outside their member's manifest directory?"
  - "internal/gateslot/reinterpret.go, FlagRustCratesNarrowing and the FlagDiffOnlyNarrowing lines it shares: if an operator follows each printed way forward on a workspace root that holds a package, what does the tier then run, and does each line describe what the rust scoper selects?"
  - "docs/rust-hub.md and internal/gateslot/template.yaml, plus the comments and messages the diff adds: does every text about the rust scoper match the behaviour of the rust-crates scope, and is every config key written in full as PATTERN-config-key-names requires?"
---

The entries follow where the changes of the next diff are expected: the derivation's edges, the operator lines and the texts that describe the scoper.
