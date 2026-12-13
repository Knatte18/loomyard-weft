---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Each segment records one persists flag instead of its two operators. A parenthesised subshell is followed by paren depth, so a closed one does not stop later assignments, unlike the proposed rule for a word opening with (. The rule also covers backquotes and here-documents."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The $ check sits in rootContaining, which rootOf, leadsInto and sourceLeadsIn all go through, plus record. resolveShellPath also returns a path uncleaned when a .. would drop a word holding a $, since the proposed check after cleaning would miss that."
  - id: F4
    disposition: fixed-differently
    reason: "eval clears every variable, as source does, instead of scanning word texts for NAME=: an eval string can also set a variable through a form with no =, such as read d."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The proposed prefix test also matches a real relative path such as ../$R. The climb mark is recognised by resolving the rest of the path again and getting the same string."
---

# Fixer report, round 1

## Changes

- F1: `splitShellSegments` marks whether an assignment in a segment holds for later ones; `apply` forgets the name when it does not.
- F2: each expansion records whether it stood in double quotes; an unquoted value holding whitespace or a glob character stays unexpanded.
- F3: a path holding a `$` matches no created repository.
  The row for a relative `-C` under `cd $S` now expects the command to count.
- F4: `apply` forgets names before `+=` or `[` and after `-v`, and `eval`, `source` and `.` clear every variable.
- F5: both fork stencils, `doc.go` and the `mutatingGitCommands` doc state which assignments resolve and that a later bare or `NAME=` word forgets one.
- F6: `describeGitDirectory` words the climbing case and the `$` case separately.
- Change description updated; `lym loom validate-description` passes.

Commits: `461c5974a`, then `714a1ed4e` for the self-check findings.

The last run of `./internal/burlerengine`, `./contracts/stencils` and `./cmd/lym` passed.

## Red checks

- Rows added in `TestFirstMutatingGitCommandScopesToForkRepositories` were run before their code: every row expecting a counted command failed by passing it.
  The changed `cd $S` row failed the same way.
- "quoted value with a space stays one word" failed with the quoted-expansion condition removed.
- "redirect of both streams backgrounds nothing" failed with the `&>` case removed.
- Not red-checked: the reworded `$` substring in `TestAuditClusterRound`, which the old message does not contain.

## Self-check

- fix-code-correctness 1, BLOCKING, backgrounded list kept its assignments: fixed.
- fix-code-correctness 2, LOW, `eval` and `source` behind a keyword or prefix assignment: fixed.
- fix-code-correctness 3, LOW, negative paren depth: fixed-differently; testing `depth != 0` still reads 0 after the next `(`, so an unmatched `)` now stops all later assignments.
- fix-code-correctness 4, LOW, unquoted empty value kept as a word: fixed-differently; the word is dropped, since leaving `$e` unexpanded still read the next operand as the subcommand.
- fix-code-consistency 1, LOW, stale line count in the change description: fixed.
- fix-code-consistency 2, LOW, stale tests and error bullets there: fixed.
- fix-code-consistency 3, LOW, unquoted-value exception missing from `cluster.go` and `doc.go`: fixed.
- fix-code-consistency 4, LOW, `persists` comment omitted a segment opened by `&`: fixed.
- fix-proposal 1, BLOCKING, same as fix-code-correctness 1: fixed.
- fix-proposal 2, MEDIUM, docs silent on values built from unset variables: fixed.
- fix-proposal 3, LOW, `../$R` reported as climbing above an anchor: fixed.
- fix-proposal 4, LOW, a changed `IFS` splits elsewhere: fixed-differently; a non-empty `IFS` value forgets every variable and stops later assignments.

## Disputed

None.

## Deferred

None.

## Rulings

None.
