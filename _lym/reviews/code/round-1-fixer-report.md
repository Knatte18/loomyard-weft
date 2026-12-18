---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "A substitution in an unquoted body makes the audit read every body of the command, not only those of its line. The rows use git commit for the ; form, since $(:; git push) splits into the word push), which the audit does not read as push on any command line."
  - id: F3
    disposition: fixed-differently
    reason: "A body with no end line makes the audit read every body of the command, which equals the proposed return of start for that body or reads more."
  - id: F4
    disposition: fixed-differently
    reason: "The proposed test of every word would read the reported loop's body, since its \"$c\" word is unreadable. Only a command name, or any word behind a wrapper such as sudo or env, is tested."
  - id: F5
    disposition: fixed-differently
    reason: "The proposed wording says any word holding a $ counts, which is not the rule the code applies. The statements give the applied rule."
  - id: F6
    disposition: fixed
---

# Fixer report, round 1

## Changes

Commit `c394cf453` (F1 to F6):

- `splitShellSegments` checks the whole command, outside the bodies, for a shell-code runner.
- A body with an unquoted delimiter that holds a `$(` or a backquote, or a body with no end line, is read as commands.
- `shellCodeRunners` gains `csh`, `tcsh`, `fish`, `su`, `ssh` and `parallel`; `shellCommandWrappers` is new.
- A runner glued to a parenthesis or a backquote, as in `(bash`, is recognized.
- The rule's statements in `shellwords.go`, `cluster.go`, `doc.go` and the change description are updated, and the F6 comment replaced.
- `TestFirstMutatingGitCommand` gains rows.

Commit `5bb5beea9` (self-check findings):

- `sudo` or `doas` with an option holding `s` or `i`, output to a `>( )` process, and a body line opening with the delimiter and `)` each make the bodies read.
- A spaced `(` no longer hides a command name.
- A `.` counts only as a command name or before a word that is no option.
- The rule's statements are updated, and rows added for the five behaviours.

Red checks, each through `TestFirstMutatingGitCommand`:

- With the runner check removed and both fallbacks of `endOfHereDocumentBodies` turned off, the new runner, end-line and `bash`-family rows reported `found = false; want true`.
- With the substitution check turned off, both unquoted substitution rows reported `found = false; want true`.
- With the quoted-delimiter condition removed, both quoted substitution rows reported `found = true; want false`.
- With the five self-check behaviours broken together, each of their five rows failed.

## Self-check

- fix-code-consistency, LOW, the change description named one exception: fixed.
- fix-code-consistency, LOW, the rule's statements omitted the wrapper rule: fixed.
- fix-code-correctness, MEDIUM, `sudo -s` and `sudo -i` bodies unread: fixed.
- fix-code-correctness, LOW, a spaced `(` hid a command name: fixed.
- fix-code-correctness, LOW, a runner in a process substitution was missed: fixed.
- fix-code-correctness, LOW, a `.` argument turned body skipping off: fixed.
- fix-proposal, MEDIUM, a reused delimiter hid a git call: fixed.
- fix-proposal, MEDIUM, a shell in a `>( )` process substitution was missed: fixed, with the correctness finding on the same case.
- fix-proposal, LOW, `sudo -s` and `sudo -i`: fixed, with the correctness finding on the same case.
- fix-proposal, LOW, a body written to a script and run by its path has no runner word: fixed-differently, stated as a limit in the change description, since no word list closes it.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
