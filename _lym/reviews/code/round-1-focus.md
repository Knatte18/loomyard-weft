---
round: 1
focus:
  - "Lost or altered rules: compare old and new text of each rewritten file under pattern/ for a rule, condition, exception, bound, or named enforcing test/lint that is gone, narrowed, widened or merged into a different meaning. Start where the cut is largest (test-speed, test-isolation, config-layers, fabric-boundary, lym-files, leaf-packages, daemon-wakeups, pair-remote, reed-panes, gate-slot), then cover the rest."
  - "Removed text that stands nowhere else: the range edits no doc.go outside internal/pattern. Sample removed passages from several files and settle whether each is held by the code, another pattern file, a contract or a doc.go, or should have moved to the package's doc.go."
  - "Kept and reworded statements against the code: check named tests, lints, symbols, paths, counts and lists in the new text, especially sentences the rewrite condensed or generalised. Where text and code differed, settle whether the text followed the code only where the code is plainly right."
  - "PATTERN.md entry changes (cwd-resolution, leaf-packages, config-layers, bolt-squash, pair-remote): is each new entry line true of the code, in agreement with its background file, and free of a changed rule? Also review unchanged entries whose background was rewritten, including any that points to something 'the background names'."
  - "References into the removed text: search Go comments, tests, stencils, docs and other pattern files for citations of a heading, list or statement in a pattern file that no longer holds it. Include the comment removed in internal/lymcwd/enforcement_test.go: is the weftname-import rule it referred to still stated and enforced as before?"
  - "The size cap in internal/pattern: check the new check, its finding kind and message, the renamed function, the read-error path, the test cases and boundary, and the doc.go paragraph against the record and the repository's own rules, including whether that paragraph agrees with the rule set the record gives for a background file."
  - "Prose rules: do the rewritten files follow scribe:prose and the repository's PATTERN text rules, without compression that makes a sentence ambiguous or hard to read?"
---

Seed pass; no round has been judged yet.
The answer key is the decision record alone, with no plan.
The range is mostly prose, so the main risk is a change of meaning that no mechanical gate sees.
