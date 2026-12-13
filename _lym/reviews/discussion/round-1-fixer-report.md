---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "D4 forwards commit -a as a brokered update-mode stage over the whole worktree, then the hooks, then a commit; D5's commit drops its all switch, so D7 needs no all-switch step. Adding the D7 step as proposed would keep a host stage that runs after the hooks, which is the ordering the finding faults."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed-differently
    reason: "The pass-through evidence is command -v git naming the shim's script in the measuring shell, not a shim log line or counter per invocation. A per-call log would add a file write to the pass-through path the figure measures. The brokered commit's evidence is the daemon's log lines matching the run count, as proposed."
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
---

# Round 1 fixer-report — discussion

Every finding's premise held against the code read: `internal/beamcli/mergeparent.go`, the Merge section of `internal/fabriccli/doc.go`, `internal/webstercli/reset.go`, `internal/fabricengine/pairbranch.go`, `internal/reedengine/identity.go`, `internal/strandbroker/facts.go` and `request.go`, `internal/creelengine/brokercall.go`, the `internal/runpusher` and `internal/gitrepo` lock docs, and `internal/agentname`'s `LYM_*` names.

## Changes

All changes are in `_lym/discussion/decision-record.md`, plus `_lym/discussion/support-log.md` (Turn 4 facts, Round 1, Q15–Q17).

- F1: D10 routes a tented merge task's `lym fabric merge-in`, `merge-stage`, `merge --continue` and `merge --abort` to the host as a new gated kind, `fabric-merge`, under D7's rules.
  The merge source is the branch `lym beam merge-parent` merges. A tier-2 criterion covers it.
- F2: D10 routes `lym webster reset --to report-head` to the host as a new gated kind, `webster-reset`, and refuses the other reset targets.
  The verb list is replaced by the search behind it, recorded in the support log's Interview (Turn 4), and the plan's audit gets a review criterion.
- F3: D4 states the hooks' environment on git 2.53.0 and lets a hook's `add` into the caller's own admin dir and index pass the refusal.
  It states that the host commit writes its tree after the hooks. A tier-2 row covers a re-staging hook.
- F4: D7 stages against a private index copy, checked for gitlinks under the stage's pathspecs before and after the add, failing closed. A host-execution row covers it.
- F5: the stage request drops its directory, and the shim rewrites pathspecs relative to the root.
  D4 refuses an effective directory whose toplevel is not the session's worktree, symlinks included, and the shim-reading criterion holds it.
- F6 (fixed differently): see the frontmatter.
- F7: D4 writes `COMMIT_EDITMSG` in the admin dir, runs `prepare-commit-msg` and `commit-msg` on it, and forwards the text as the hooks left it. A tier-2 row covers a rewriting hook.
- F8: D7 tries the remote-refs lock without waiting and re-reads the floor under it before the swap. A host-execution row covers it.
- F9: D2's resolver skips every PATH entry under the shim root, and the gitexec criterion has the second-binary case.
- F10: D7 runs the host's worktree-touching git under a tenter confinement and states the bound.
- F11 (fixed differently): see the frontmatter.
- F12: D3 names `LYM_CODE_STORE` (new), set by `tentaccount.go`'s environment.
  D6 reads the own branch from the slug through a new local-branch-only pair read, and refuses ref writes in the prime, which has no recorded branch.
- F13: D6 defines a ref-moving reset; a reset to HEAD's commit moves no ref. Decide rows added.
- F14: the path form of `reset` passes through. The paths field and the path-form rows are dropped.
- F15: D4 refuses `--git-dir`, `--work-tree` and `--namespace` on a forwarded subcommand, and D3 counts the alias config read.
- F16: D6 trusts only reflog entries carrying the broker's mark, which D7 writes. D1 rewrites a differing script.
- F17: D5 picks the client's after-accept message per broker verb.

No test was added or changed: the target is a decision record, so nothing was red-checked.

### Gate repair

The gate found both `## PATTERN changes` rule texts over the 280-character cap: 306 for `PATTERN-tent-git-writes` and 356 for `PATTERN-strand-broker`.
Both are shortened to 269 and 275 characters, with the same rules:
- `PATTERN-tent-git-writes` drops the shim's place on PATH, which D1 states.
- `PATTERN-strand-broker` names the caller text as typed git and merge fields, which D5 and D10 detail.

## Self-check

The fork reports are saved beside this report. No fork created a throwaway repository that was left on disk.

- fix-claims, BLOCKING: merge-in's source named the task's own origin record. Fixed: D10 names the beam's parent branch, as `lym beam merge-parent` reads it.
- fix-consistency, MEDIUM: the `webster-reset` run contradicts "no ref but the own branch". Fixed: D10 states the exception, with the target read from lym's records.
- fix-consistency, MEDIUM: D10's host runs miss D7's confinement. Fixed.
- fix-consistency, MEDIUM: the PATTERN-strand-broker line and the Constraints bullet still said strand requests carry no caller text. Fixed: both now name the git request and `fabric-merge`. The tent-git-writes line now names gated runs.
- fix-consistency, MEDIUM: D4's root-relative rationale overclaimed. Fixed.
- fix-consistency, LOW: D6's rationale said "unconfined". Fixed.
- fix-consistency, LOW, with fix-proposal, LOW: the two reset definitions disagreed. Fixed: one definition covers HEAD's commit.
- fix-consistency, LOW: the merge ways forward were stale. Fixed in D4's message and D6's in-progress row.
- fix-way-forward, MEDIUM, with fix-proposal, MEDIUM: a gitlink anywhere in the index refused every stage. Fixed: D7 scopes the check to the pathspecs, and the bound gives the submodule case and its way forward.
- fix-way-forward, MEDIUM: `webster-reset` did not wait for its run. Fixed.
- fix-way-forward, LOW: the prime's refusal pointed a tented agent at the host shell. Fixed: it names the operator committing from a host shell.
- fix-way-forward, LOW: the `:` magic refusal had no fitting way forward. Fixed.
- fix-proposal, MEDIUM: a symlinked current directory was rewritten into the wrong worktree. Fixed: D4 refuses on the toplevel.
- fix-proposal, MEDIUM: the confinement had no grant for the index copy. Fixed: the copy lives under the per-user state dir and is granted.
- fix-proposal, MEDIUM: the rename skipped `index.lock`. Fixed: D7 holds `index.lock` and writes through it.
- fix-proposal, MEDIUM: pairs made under an earlier prefix lost their own branch. Fixed: the own-branch read covers earlier prefixes.
- fix-proposal, LOW: `--no-verify` suppressed `prepare-commit-msg`. Fixed.
- fix-proposal, LOW: the host reset could wait on the lock past the cap. Fixed: it tries without waiting and refuses with a retry.

## Disputed

None.

## Deferred

None.

## Rulings

None.
