# Load the orchestrator's skills in their own turn after a compaction too

After a compaction, the hub orchestrator session received the scribe plugin's `SessionStart:compact` hook text asking it to load its skills,
but as context text, not a user turn.
The session did not load them and went on writing without its prose rules.
A typed user turn is what makes a session load skills, and the reload sequence already typed one after `/clear`.

The reload sequence in `internal/orchengine` now runs its skills step after every compaction as well as after `/clear`:
plugins, then the skills load with its optional retry step, then the role pointer.
This covers a compaction the watcher starts, which it reads in its compacting phase,
and an auto-compaction or a `/compact` the operator types by hand;
the watcher finds those two in idle as a main-chain compaction boundary.

## Design

- The skills step is the existing one, unchanged:
  it loads the orch role's skills from `agents.yaml`, the list a fresh launch loads,
  types the same one-turn load message every starting run gets, and classifies the turn with the shared check.
  No second skill list exists.
- `State.ReloadSkipsSkills` (`reload_skips_skills` in the persisted state) and the `skipsSkills` parameter of `startReload` are removed,
  since no reload skips the skills any more.
  A state file written by an older binary still parses; the dropped field is ignored.
- The load turn is verified as every agent's is: each named skill must show a Skill call and its result in the transcript,
  with one retry for the missing ones.
  The reply text (`ok` followed by the skill names) is not checked; no agent's load check reads it.
- When the session-start hook has already delivered the pointer after a compaction, the pointer step is still skipped as before,
  so in that case the pointer reaches the session before the skills turn.
  The comments in `contracts/orchrole/orch-role.md`, `contracts/stencils/orch/orch-template-reload.md` and `internal/orchengine/doc.go` now say so.

## Check by hand

- The load turn's reply text is not verified, only the per-skill Skill calls (`settleSkillTurn` in `internal/orchengine/watcher.go`).
  Confirm that is enough, or open a follow-up for a reply-text check.
- Not run against a live session: compact a running orchestrator session (auto, watcher-started, and a typed `/compact`)
  and confirm one skills-load turn arrives after the plugins reload and that the skills load.
  The role pointer follows that turn, or precedes it when the session-start hook delivered it.

## Merge danger

**Door:** two-way
**Blast radius:** orchengine
