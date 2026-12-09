# Shorten the orch role main file, moving rare events to side files

`orch-role-trim` · Task · enhancement, orch, docs

Depends on: [`orch-prompt-in-bolt`](design-orch-prompt-in-bolt.md)

## What was seen

The orch role's main file, `contracts/orchrole/orch-role.md`, is long, and every orch session loads it whole at each start.
Much of it covers events an orch meets rarely, such as the catalogue of notices, a run's pull request, Remote Control,
Codex runs and the IDE, or the refusals of `lym loom decision add` during Record-Write.
Parts of it repeat what the `ly:board` and `board-policy` skills say.
The side files beside it (`role-*.md`) already hold what a rarer event needs, read only when that event comes.

## The change (operator, 2026-12-09)

Make the main file far shorter, keeping every behaviour the orch needs.

1. First find which sections orchs use.
   Read the orch session transcripts of the last seven days,
   under `~/.claude-account1/projects/` in the directory named after the hub's prime path,
   and count for each section of the main file how often an orch acted on it.
   Commit the counts as a short report under `docs/research/`.
2. Then edit the role:
   - Keep in the main file what an orch needs in most sessions.
   - Move what only a rarer event needs into a side file, new or existing, and leave one line in the main file's list
     of side files naming the event that makes the orch read it.
   - Cut every passage that repeats a skill the orch loads, or another passage of the role.
   - Cut a rule only when it is obsolete or stated elsewhere that the orch loads;
     never cut a rule on how the operator's go-ahead, a release, autonomy mail or a knock-off works.
3. The change description lists each rule moved, with where it went, and each rule cut, with why.

Keep the role's existing tests passing, and update any test or doc that names a moved section.
