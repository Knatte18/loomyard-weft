---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: handler
    location: internal/burlerengine/cluster_test.go:799
    summary: The Loosened-Check trailer on c6524c1f gives an argument about git semantics as the cause of flipping the branch.main.remote row, not a measurement
    fix: "In a throwaway repository under .scratch/, run the dropped row's case against real git. Run git init --bare on a bare repository and git init on a working repository with one commit. Then run git -C <work> config branch.main.remote x and git -C <work> push <bare path> main, and record that the push lands in the bare repository (git -C <bare> rev-parse main matches the work HEAD). Make a new commit, never an amend, whose Loosened-Check: trailer names TestFirstMutatingGitCommandScopesToForkRepositories, the dropped row \"push after a branch key that may redirect it\", and that measured result as the cause. Unverified: that the replacement rows still fail once keyMayRedirectPush is reverted to the plain prefix check. The halted-command row does by the trace in this review; check it with the gate."
  - id: F2
    severity: NIT
    class: consistency
    origin: handler
    location: internal/burlerengine/cluster.go:202
    summary: "The new sentence's clause \"unless a section rename or removal names them\" attaches to \"They pick refs ...\" instead of to \"are not such keys\", so it reads as if a rename changes what the keys pick"
    fix: "In cluster.go:202-203 and doc.go:322-323, replace the two added lines with three: \"A remote's fetch or push key and a branch's remote, pushremote or merge key are not such keys,\" / \"unless a section rename or removal names them.\" / \"They pick refs, or the upstream of a push with no destination.\" Keep the two files' wording identical."
---

### [LOW] Loosened-Check trailer gives no measured cause

**Location:** `internal/burlerengine/cluster_test.go:799`, commit c6524c1f's `Loosened-Check:` trailer.
**Issue:** The diff flips the row "push after a branch key that may redirect it": `git -C /tmp/r push /tmp/b.git main` after `config branch.main.remote x` used to count, and now it does not.
The trailer gives the cause as "git push with a named destination reaches that destination whatever branch.<name>.remote holds".
That is a correct claim about git, and the flip is the change the goal needs, since the halted command sets `branch.main.remote` and `branch.main.merge` before it pushes.
But the rubric's "Loosened checks" bullet asks for a measured cause, and this one is an argument.
The fixer can measure the cause on the branch with a throwaway repository, so the finding stays LOW.
A push with no destination after a branch key still counts, under `rulePushNoDestination` (`cluster.go:405-407`), so the dropped row loses no coverage of a destination-less push.

### [NIT] The "unless" clause attaches to the wrong verb

**Location:** `internal/burlerengine/cluster.go:202-203` and `internal/burlerengine/doc.go:322-323`.
**Issue:** "They pick refs or the upstream of a push with no destination, unless a section rename or removal names them."
The code's rule is that these keys stop counting unless a rename or removal names them (`cluster.go:328-332`).
The sentence ties the exception to what the keys pick, which the code does not decide.

## Rejected

- lens:code-scope F1 (`remote.<n>.push`, `branch.<n>.pushremote` and the `-c` and `--config-env` forms go beyond the halted command): the diff states one rule, a key that cannot change the repository a push with a destination reaches, in one function (`keyMayRedirectPush`), and `settingMayRedirectPush` shares it. Fixing the halted case alone would leave the same false positive for the sibling keys. The forks traced no input that this wider rule lets through wrongly, so it is the design of the fix the goal asks for, not unrequested scope.
- lens:code-affected-set finding 1 (the fork and fixer-check stencils still forbid every push after any `remote.` or `branch.` key): those stencils set the rule a fork follows. They do not describe the audit, and a stricter rule stays true and safe, as the lens itself notes. The goal asks for no stencil change, and the diff changes no stencil, so the rubric's "Stencil wording" check has nothing to apply to.

## Focus directives settled

- `keyMayRedirectPush`: sound. Dotted subsections take their last segment as the variable, as git does. A key with no subsection (`remote.fetch`, `branch.remote`) or an empty subsection falls back to the prefix check and counts. The whole key is lowercased, and only section and variable decide the result, so the subsection's case never matters. A remote with a fetch or push key and no URL gets its name as its URL in git, and the audit places that name the same way: as a remote, or as a path.
- The `others` check: a word dropped because it equals a key can only be a value or option value equal to that key. When the key is push-neutral, no such word can redirect a push. A redirect key in any other position stays in `others` and counts. Under rename or remove, every key falls back to the prefix check.
- `readGitConfigArgs`: `--rem` and `--ren` and longer prefixes, the `remove-section` subcommand, a subcommand after a leading valued option, and a call with no operands are all read correctly.
- Scope: the halted command, taken in full from the fork transcript, failed only on `rulePushAfterRedirectKey`. The audit already resolved `$d` and the `remote add origin $d/o.git` URL before this diff. The new row reproduces that command with read-only tail segments left out, and it exercises the variable resolution.
- Tests: the replaced row's destination-less case is still covered by `rulePushNoDestination`. The halted-command row fails without the change. The rename row fails without the `namesSections` fallback.
- Comments: `doc.go` and `cluster.go` carry the same new text, and it matches the code, apart from F2.
