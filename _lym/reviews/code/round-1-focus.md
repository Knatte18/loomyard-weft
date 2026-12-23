---
round: 1
focus:
  - "internal/landingshed/finalize_integration_test.go, TestFinalize_OverRealHub: settle for each of D3's five steps whether the flow really drives it through the real verify code and real seams (failed-tier halt rather than no-code-judged halt, dirty tree, parent moved twice with only the gated tree landing, ahead and diverged upstream refused before any merge into the parent with state undone afterwards, leftovers on landing and on resume with kept file and nested repository), and whether each assertion can fail if the guarded behaviour breaks."
  - "Deleted tests and rows across internal/landingshed (commitstatus_test.go, finalize_gate_test.go, finalize_handoff_test.go, finalize_test.go, publish_test.go, publish_verify_test.go, verifygate_test.go and the trimmed files): does any one alone guard lost work, an ungated landing, a wrong push, removal of a pair in use or a wrong record, so that D2 or D3's kept list required keeping it?"
  - "Part boundaries: did the diff remove or trim tests or rows that D11 and D3 leave to L2, L3, L4 or L5, and conversely does a Finalize, pre-merge or commit-status test that no later part names, or a row replaced by steps 1 to 3, still stand without a place on D3's kept list?"
  - "Each Loosened-Check line in the commit messages: is the named holder of the removed outcome still present in the final tree and does it reach that outcome, and do the counts and reasons match the diff (the two TestFinalize_StuckReasons lines disagree)?"
  - "internal/landingshed/landing_fixture_test.go and the files it was split from: is shared fixture content unused, or did a deleted test leave a production function without a caller (PATTERN-test-only-code), or a comment, doc or guard list naming a test, file or function that no longer exists?"
  - "docs/research changes: do the stand-in rows in loom-landing.md, the outcome lines and the README entries match the tree (files and fake names listed, what still stands), including the row D3 and the goal say this part empties?"
  - "D12 and the change description: are production lines, test lines, top-level tests and tier1 git calls stated before and after, are kept tests outside D3's list named with their risk or D2 bullet, and do the figures show no rise?"
---

Seed focus from the decision record, the commit messages and the diff stat; the test code itself has not been judged.
