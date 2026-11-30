---
round: 3
focus:
  - "PATTERN-config-key-names requires a config key named in a doc or comment in full, as <module>.<dotted path>. Check the `## The fit` section of docs/research/weaver/dag-estimate-calibration-2026-11-30.md and the dag profile doc comment in internal/batcher/doc.go (around lines 104-105): are the keys orientation, message_context, fork_messages, target_messages, test_file_messages and uses_messages named as batcher.profiles.dag.weights.<key>?"
  - "Does any other doc, comment or stencil that the diff adds or changes name a config key by its last segment or a partial path?"
---
