---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The key's file is read through git (Repo.FileAt), not FileAtRevision: the in-process reader cannot open every repository git can, such as one with extensions.worktreeConfig, and a hand push there would be refused."
  - id: F4
    disposition: fixed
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
    reason: "The sentence about renaming a file stands in SecretFileError, not in SecretFileWayForward: the failed-push caller of the way forward holds commit names only and cannot tell whether a file was refused, while the error it prints beside it can."
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed-differently
    reason: "The seed is checked (it records the URL the clone was given, which lym did not write), so no exception is added to the PATTERN. The check is called from PushCloneBoard in clone.go, ahead of pushCloneSeed, since destroy.go is at its file-length limit; it ends through AbandonSeededClone."
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed
---

# Fixer report, code round 1

## What changed

- F1, F2, F10, F13, F15 (`internal/gitrepo/handpush.go`, `doc.go`):
  `PushArgs` refuses `--no-d*` other than `--no-delete`, a submodule-pushing `--recurse-submodules` and a source that names no commit,
  passes object names to `admit`, repeats the dry run under the remote-refs lock, names rejected refs, and logs the landed push.
  The second dry run passes `--no-verify`, from the self-check.
- F2, F17 (`pattern/PATTERN-fabric-boundary.md`): names the `PushArgs` window as the one exception, and restores the rule on `AllowPush`.
- F3 (`internal/secretform`, `internal/fabricengine/secretfiles.go`): `HoldsKeyLines`, `Match.LastLine` and `PrivateKeyForm` support reading the whole file for a key whose header the commit did not add.
- F4 (`internal/secretform/secretform.go`): the `ghs_` form admits dots, dashes and underscores but ends on no dot; two Slack `xoxe` forms added.
  Slack's token rotation page states the prefixes and no length or character set, so both stay unverified.
- F5: records archive tags are filtered like code tags, and `archiveTagPushOf` holds the publishable check.
- F6: a refused push of the prime's records no longer holds back the pair's push. No test added.
- F7: the assertion looks for `fabriclayout.HandPushVerb`.
- F8, F9, F18: the refusal names only steps that work where it is shown.
- F11: the bound on a second remote is in the `git-push` help, `HandPush`'s doc and `docs/security.md`.
- F12: `AddedTexts` runs with `--attr-source` set to the repository's empty tree, asked from git.
  It ran on the gate's git; git 2.43 and a SHA-256 repository were not run.
- F14: the hand-push row allows `--dir` with its value ahead of the verb.
  That cobra runs the verb for that word order was not run.
- F16: `refuseSecretSeed` checks the records tip and the board before the first seed push. No test added: no existing test drives a seeded clone's push.
- F19: the test row quotes a neutral reason.
- `cmd/lym/gitrepoboundary_test.go`: `planPush` added to the pinned list of methods that run git.

No top-level test function or test file was added.

## Red checks

Each was run with the covered code broken, seen to fail, and restored; `git status` was clean afterwards.

- F1: `TestPushAndFetch` failed with the flag refusal skipped (`--no-dry-run` reached admission), and so did the `--recurse-submodules=on-demand` case.
- F2, F10: `TestPushAndFetch` failed with the moved-ref comparison weakened, the no-commit refusal skipped, and the refspec cut at the first colon.
- F3: `TestPushPairAnchored_LandsBothSidesAndClassifiesEachRejection` (the text case) failed with the whole-file read skipped.
- F7: the same test (the secret-file case) failed with the publishable check dropped from `archiveTagPushOf`.
- F4: `TestFind_ReportsOnlyCertainForms` failed on the three new rows.
- F12: `TestLocalWrites/Staging` failed with `--attr-source=HEAD`.
- F14: `TestRows_PatternsDenyAndAllow/hand-push_dir_ahead_of_the_verb` failed with the old flag pattern.

## Gate

`lym gate test --guards --upto 1` passed after the fixes, and again over the packages the self-check fixes touched.

## Self-check

- fix-code-consistency, MEDIUM, `doc.go` "It" reads as `PushArgs`: fixed as proposed.
- fix-code-consistency, LOW, stale `AbandonSeededClone` doc: fixed as proposed.
- fix-code-correctness, LOW, the key's file read through the in-process reader: fixed as proposed by the fix-proposal lens (merged with the next).
- fix-proposal, MEDIUM, the same read refuses pushes in repositories only git opens: fixed with `Repo.FileAt`.
- fix-proposal, LOW, the pre-push hook runs under the remote-refs lock: fixed as proposed.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
