# Resume the orch's session when it is left in its pane

When the operator leaves an orch session in its pane, for example with Ctrl+C twice, the watcher relaunches the orch.
Until now that relaunch was always fresh: it started from the last handoff note, and the session's conversation was lost.
An operator who leaves the orch so that it picks up changed settings lost the conversation every time.

The relaunch now resumes the recorded session, `State.SessionID`, the same way `lym beam start` does.
The new process reads the current settings, rules and skills, and the orch keeps its conversation.
It launches fresh from the last handoff only where this machine holds no transcript of that session,
the fallback `launchOrch` already has.
The note naming how to end the beam and the hub still joins the prompt, whether the launch resumes or starts fresh.
The guard against a relaunch loop does not change: a session that ends within a minute of its launch still ends the watcher.

## Changes

- `internal/orchcli/watch.go`: `relaunchAfterExit` restarts with `fresh` false and asks for the exit note on a resume too.
  The watcher resolves the beam slug once, at its start, and passes it in.
  This keeps git out of the relaunch path, and the tier-0 harness can drive the relaunch.
- `internal/orchcli/launchnote.go` (new): `launchNote` holds a note's text and whether a resume's restart prompt carries it.
  `joinNote` joins a note to a prompt.
- `internal/orchcli/start.go`: `relaunchOrch`, `relaunchStrand` and `launchOrch` take a `launchNote`.
  `resumeOrch` joins the note to the restart prompt when the note asks for it.
  The reconcile note from `lym beam start` and the account relaunch keep their earlier behaviour: the reconcile note joins only a fresh launch's prompt.
  The file shrinks by two lines, and its file-length ratchet entry drops to match.
- `contracts/stencils/orch/orch-template-exit-relaunch.md`: the note no longer says the orch was relaunched from its last handoff, since it usually resumes now.
- Package docs of `orchcli` and `orchengine`, and the `OrchRestart.Exited` doc, describe the resume.

## Design decisions

- The exit note joins the resume's restart prompt, not only a fresh launch's prompt.
  The resumed orch still has to tell the operator that leaving it relaunches it, and how to end the beam and the hub.
- A resume that the session itself refuses at its first turn end still restarts through the watcher's existing fresh restart.
  That restart carries no exit note, as before this change.

## Tests

`TestRelaunchAfterExit_ResumesTheSessionWithTheExitNote` in `internal/orchcli/start_test.go` drives `relaunchAfterExit` over the start harness.
Its first row checks that the launch resumes the recorded session and that its prompt carries the exit note.
Its second row checks that, when this machine holds no transcript, the relaunch launches fresh and that prompt carries the note.
On the old code the relaunch never resumes, so the first row fails there.
`TestRelaunchOrch_RestartsOverTheLiveLimitedStrand` passes the note as a `launchNote` and is otherwise unchanged.

## Merge danger

**Door:** two-way
**Blast radius:** orch

A wrong change breaks only how the orch comes back after it is left in its pane, and a revert restores the fresh relaunch.
Another branch in flight also edits `internal/orchengine/doc.go`.
This change touches only that file's "A session ended in its pane" paragraph.
