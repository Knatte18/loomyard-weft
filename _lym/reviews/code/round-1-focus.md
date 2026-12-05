---
round: 1
focus:
  - "internal/dobbyengine/state.go and state_test.go: the persisted per-run key `severe` is read into `knock_off`; settle whether a state file written by the old build loads without losing the memory, and whether the write path drops the old key cleanly or leaves both keys to disagree."
  - "internal/hubevents/event.go: the old kind `severe-post` must decode as `knock-off` and the new kind must write; settle whether every reader of the event kind and the `action` field takes the old name too (digest, importance, replay of another machine's lines)."
  - "The `[operator] knock-off <slug>:` line: settle whether its producer in dobbyengine, slackengine's mention check in inbound.go and outbound.go, creelengine's slackpost slug reader and reportengine's digest parser agree on the exact prefix, including the space and the colon, and whether any other parser or producer of the old prefix remains (search the repo, not only the diff)."
  - "contracts/orchrole/role-autonomy.md and orch-role.md: judge against decision D7 and its acceptance criterion; settle whether an `orch` cell at `full` and a board call no row names read as taken and reported afterwards, never proposed, and whether the `profile-or-project` row covers taking an entry out of a project and still counts only when the project's chain sets autonomy or a triage key."
  - "internal/stopclass/actions.go and stopclass.go: the diff renames and rewords; settle whether any row, cell or level comparison changed meaning, and whether no Go outside `internal/stopclass` compares a level."
  - "Leftover old name: the diff must replace `severe halt` everywhere the record lists (code, stencils, orch role files, docs, glossary); settle whether any identifier, comment, stencil or doc that means the stop-for-operator concept still says severe, and whether the hits that remain (the legacy key and kind, `most severe first` in retro text) are unrelated or deliberate."
  - "The renamed files `knockoff.go`, `knockoffmention.go` and their tests: settle whether the rename moved logic unchanged apart from names, or slipped in a behavior change; read the two commits that fixed the post tests for whether they loosened an assertion beyond the space they name."
  - "Scope: the record lists packages with approximate changed lines; settle whether the diff touches any package or behavior the entries do not license (internal/dobbyengine runstall.go, stopstall.go, waitreminder.go, loop.go, piecer.go, config.go, gatehold.go changed beyond the rename)."
  - "The change description at _lym/landing/summary.md, when present: check its claims, its `## Merge danger` door and blast radius against the persisted-name migration, which changes a state and event format that older binaries read."
---

Seed focus for round 1 over the rename of severe halt to knock-off and decision D7.
The base review follows the rubric in full; these entries only set where to look first.
