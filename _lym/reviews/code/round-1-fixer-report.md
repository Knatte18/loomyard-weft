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
---

## Changes

All findings share `docs/security.md`, so they are one commit, `148b42f02`.
The self-check fixes are a second commit, `c2cc08e58`.
`lym gate test --guards` passed before each commit.
Its first run failed `TestEnforcement_FabricVocabulary`, on a link anchor in the new text, which was removed.
No test was added or changed, so nothing was red-checked.
No comment was changed.

- F1: the config-write bullet now says what every agent session, a task session and the hub's orch are refused or allowed,
  and Open risks holds the orch's config writes.
- F2: Open risks holds the hostile dependency and the trusted providers;
  the two bullets under What it does not defend against name them only.
- F3: added the raw `git push`, creel's sender identity off Linux and the dev-mode view script.
  From the remaining bounds of the cited documents, added that own-user mode confines the runs and not the server
  (`lymnet/farmserve/doc.go`, Own-user mode).
- F4: the vetting item cites `16a933a1f`.
- F5: the landing item names the halt on a file an editor or direnv runs on its own.
- The board note `accept-open-security-risks` matches the page, with its brief's count corrected.
  It is a board write, outside the worktree.

## Self-check

Every fork returned a report.

- fix-code-consistency, LOW, only one of the two sessions exempt from the push guard is named: fixed.
- fix-code-consistency, LOW, the sandbox exception leaves out `creel`: fixed.
- fix-proposal, LOW, the same push exemption: fixed, merged with the first.
- fix-code-correctness, LOW, the same `creel` exception: fixed, merged with the second.

## Disputed

## Deferred

## Handed to the parent

## Rulings
