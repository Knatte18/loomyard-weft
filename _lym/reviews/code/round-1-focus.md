---
round: 1
focus:
  - "internal/gitexec/confine.go fixedOverrides and confine_unix_test.go: do all three keys (safe.bareRepository=explicit, submodule.recurse=false, diff.ignoreSubmodules=all) land with the exact values the record names, and does the new test actually fail if one is dropped?"
  - "internal/gitrepo/gitrepo.go (+26 lines) and internal/fabricengine/seedlocalbares.go: the record asks only for the three overrides and a doc update, so settle what these changes do and whether they are scope the record names or a needed consequence of safe.bareRepository=explicit (bare repos reached implicitly)."
  - "The many integration test edits (battencli, boardengine, fabricengine, gitrepo, loomcli, pairteardown, cmd/lym/rawgitmutation_test.go): do they only adapt to explicit bare-repository access, or do they loosen what the tests check?"
  - "internal/gitexec/doc.go Repository config section and internal/gitrepo/doc.go: does the doc state the three keys accurately, and say that B1 is narrowed and not closed, as the record says?"
  - "pattern/PATTERN-gitrepo-client-boundary.md: does the changed wording match the code change, and do any callers or other PATTERN files still describe the old behavior?"
  - "Call sites that run git on a bare repository outside gitexec confinement or through another path: is any left that safe.bareRepository=explicit breaks, in production code and not only tests?"
  - "Commit messages: do they describe the departures from the record, if any, and the narrowing claim without overstating it?"
---

Seed focus from the record's Idea section and the diff stat. The `Do not flag` list was checked for each entry.
