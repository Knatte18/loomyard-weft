## Goal

````markdown
Imported from [issue #446](https://github.com/Knatte18/loomyard/issues/446).

## What happened

Two runs halted `failed` with anomaly `producer-hard-failure` because the burler fork audit rejected a fork's git experiment in a throwaway repository that the same command created under `.scratch/`.

At `Code-Burler-Fix` (round 1, a twill fixer fork), the rejected command was:

```
d=.scratch/gitcheck-fix-proposal; git init -q .scratch/gitcheck-fix-proposal && git -C $d -c user.name=a -c user.email=a@b commit -q --allow-empty -m base && sha=$(git -C $d rev-parse HEAD) && git -C $d config -f .gitmodules submodule.x.path .vscode && ...
```

At `Discussion-Burler-Review` (round 1, a review fork), the rejected command opened:

```
set -u; B=<worktree>/.scratch/gitcheck-bound-breaker; mkdir -p $B && git -C $B init -q main && git -C $B/main -c user.name=t -c user.email=t@t commit -q --allow-empty -m root && git -C $B/main worktree add -q $B/wt -b task 2>&1; W=$B/wt; ...
```

and ended by removing that directory.

Both were reported as:

```
counted as a state-changing git command outside every repository the fork created — a fork must never run a state-mutating git command that may change a repository it did not create; way forward: inspect the target's working tree, HEAD, branches, tags and remotes for what the fork changed, undo it, and resume the run
```

## Why it is abnormal

`internal/burlerengine/doc.go` says a mutating invocation passes inside a repository the fork created, "So a fork may experiment on a throwaway repository under `.scratch`."
Both commands did that, yet each failed the whole round and stopped the run.
The likely cause is that the audit does not resolve a directory held in a shell variable (`$d`, `$B`, `$W`), since the same doc says an unresolvable directory never passes; the notes do not confirm this.

## What to do

- Resolve simple same-command variable assignments when the audit maps a `git -C` directory to a created repository.
- Where that is not possible, tell the fork in its prompt to write literal paths, so the rule is known before it runs a command.
- Name the unresolved directory in the error, so the halt does not send the operator to inspect a target that was never touched.

Provenance: agents-never-write-autorun-files/loom-halt.md, tent-git-writes-via-broker/loom-halt.md
````

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - skipped-or-confined-assignment-sets-variable (class design, severity MEDIUM, open in rounds 1)
  - unexpanded-dollar-path-matches-repository (class design, severity MEDIUM, open in rounds 1)
  - unquoted-expansion-not-field-split (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
