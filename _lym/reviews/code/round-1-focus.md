---
round: 1
focus:
  - "internal/cleanupcli/subordinatetree_linux.go and subordinatetree_other.go: does the sub-uid tree removal use the same user namespace mapping as the test (unshare --map-auto --map-root-user), and does it fail safely, with no wrong deletion, when the mapping or the tool is unavailable or on non-Linux?"
  - "internal/lymtemp/sweep.go and internal/cleanupcli/segments.go: does the sweep reach the dead run's sub-uid-owned tree, and does it leave a live run's tree alone? Check that the path guard keeps removal inside the shared /tmp/lym-<uid> root."
  - "Tests in sweep_test.go, subordinatetree_linux_test.go and cleanup_integration_test.go: do they build a real unremovable sub-uid case or only a stand-in, and do they depend on what other runs left in the shared temp root, which the Idea says they must not?"
  - "Scope against the Idea: the record offers two options, a sweep that removes the tree or a farm test store the owner can remove. Does the diff land one coherently, and are the doc.go and root.go changes consistent with the code?"
---

Seed focus from the decision record and the diff stat. Entries name places and questions only.
