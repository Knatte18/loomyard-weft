---
round: 2
focus:
  - "internal/fabricengine/anchormove.go (moveWeftContent, requireAbsent) against internal/fabriccore: where are the decisions on skipped names, tracked versus staged-only pathspec, occupied destination and commit message made, and do messages, error types, read order, git process count and the callers in anchorchange.go and addanchor.go behave as at the merge base?"
  - "internal/fabricengine/anchorchange.go, moveWeft's runner wrapper and undoError: which error is reported as the cause when the integration's upstream read fails and an undo step also fails, compared with the merge base?"
  - "internal/fabricengine/anchorchange.go, AnchorChange.rollback, recordLymDirs and the under-lock read before an undo, with AnchorRollback in internal/fabriccore: what happens when looking for .lym under the old or the new anchor errors, and which rows of internal/fabriccore/anchorchange_test.go check the failed-look branches?"
  - "Test assertions removed or narrowed against the review base, including internal/fabricengine/recordslayout_integration_test.go (TestOriginNamespaceAt), treeanchor_integration_test.go, committedfile_integration_test.go and any test deleted by later commits: is each still held elsewhere no looser, or named in a Loosened-Check trailer with a measured cause?"
  - "Fabric's test line total over internal/fabricengine, internal/fabriccore, internal/fabriccli, internal/fabriclayout and internal/testkit/fabrickit, merge base against HEAD: does this part shrink the test code it touches, as the decision record's added entry on cutting fabric's test code asks?"
  - "docs/research/speed/fabric-core-remeasure-2026-12-01.md: do the commit it names as measured and its figures describe the final tree of the range, including later changes to fabric's code, tests and live-state matrix?"
---
