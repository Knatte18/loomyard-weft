---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed clause names only --git-dir and --work-tree and says any git remote call. recordRemote triggers only on add, set-url, rename, remove and rm (cluster.go gitRemoteChangingVerbs, recordRemote), and the directory is also unresolved after a bare cd or cd - (runsMutatingGit, the cd case). The briefs say any git remote change run under --git-dir or --work-tree or after a bare cd or cd -."
  - id: F4
    disposition: fixed-differently
    reason: "The proposed text names the working tree, HEAD, branches and tags, which still misses a push from the target, one of the cases the finding names: pushMutates counts it and it changes a remote, not a local branch. The way forward also names remotes."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed-differently
    reason: "The type doc is reworded as proposed. The proposed sentence for mutatingGitCommands runs past the 120-character comment line limit with no clause break, so it reads 'each command that may change state through git in a repository the fork did not create'."
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
---

## Changes

Commits: `f1c8af153` (the findings), `e68076935` (the self-check) and the later `burler: fix gate` commit. None is pushed by this session.

- Gate finding: the `targetUntouched` field doc in `cluster.go` wrapped mid-sentence. It is rewritten as one sentence per line.

- F1, F2, F3: `burler-cluster-fan.md` and `burler-fix-self-check.md` ban writes outside a throwaway repository the fork created, require `git worktree add` to run from a throwaway, and name the unresolved `git remote` change as a push trigger. `doc.go` names that trigger too.
- F4: the revert way forward in `cluster.go` asks to inspect the working tree, HEAD, branches, tags and remotes. `revertWayForward` in `cluster_test.go` matches. `fix_test.go` also asserted the old text, which the review did not name; its substring now holds the new text through "remotes".
- F5: the untouched-push message is reworded as proposed. The no-push untouched message made the same "no fork wrote a file" claim, so it is reworded too, as are the package doc sentence and the `targetUntouched` field doc.
- F6: `pushMutates` tests `isGitURL` before the path check, after the named-remote lookup. New rule row for `host:repo`.
- F7: new row pinning that the first counted invocation names the rule; the test doc says so.
- F8: the Tests claim in `_lym/landing/summary.md` is reworded. The summary's brief, way-forward and package-doc statements are brought in line with this round's changes. The file is not committed by this session.
- F9, F10, F11: doc and test comments reworded.

Gate: `lym gate test ./internal/burlerengine ./contracts/stencils`, run after the last edit, 869 passed, 0 failed, 4 skipped (tier0).

## Self-check

- fix-code-correctness: no findings.
- fix-proposal: no findings.
- fix-consistency, LOW, `doc.go` and the `targetUntouched` field doc overstate the untouched case when a push was counted: fixed.
- fix-consistency, LOW, `summary.md` leaves out behaviour this round changed: fixed.
- fix-affected-set, LOW, the `violationWayForward` doc comment kept the old "no fork wrote" framing: fixed.

## Disputed

## Deferred

## Rulings
