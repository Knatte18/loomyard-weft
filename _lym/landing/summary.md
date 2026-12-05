# orch: relaunch an orch left with Ctrl+C twice, add a beam stop button

Leaving the orch session with Ctrl+C twice ended the orch alone.
The tmux server, dobby and every other strand kept running, and bringing the orch back by hand was awkward.
The `lym orch` watcher now relaunches an orch whose session ended in its pane, in the prime and in a beam alike.
The relaunch is fresh, from the last handoff.
Its prompt carries a one-line note that has the orch tell the operator how to stop what they may have meant to stop:
the beam's stop button (`lym beam stop <slug>`) for a beam, and `lym area stop` for the whole hub,
or the stop button on the prime's status bar for a hub that runs in no area.
For the prime's orch the note names no beam.

## What changes

- `orchengine.Session.StrandAlive` becomes `StrandPresence`, which answers `StrandLive`, `StrandExited` or `StrandDown`.
  `runnerSession` in `orchcli/session.go` reads a strand as exited only when reed tracks it, the strand is neither held nor retiring,
  and its pane is dead or back at the shell it started with.
  Every other not-live strand reads down.
- A tick that finds the strand not live goes through the new `Watcher.strandNotLive`.
  A down strand ends the watcher as before, which keeps `lym orch stop` and `lym beam stop` final.
  An exited strand runs the beam's owner check first, so a beam another machine now owns is stopped, not relaunched.
  It is then relaunched through the new `OrchRestart.Exited`, wired in `orchcli/watch.go` as `relaunchAfterExit`.
  A watcher never told `OrchRestart.Exited` ends when the session ends, as before.
- `relaunchOrch` and `restartForWatcher` take a `note` that joins the prompt of a fresh launch;
  the usage-limit and refused-resume restarts pass none.
- The note is the new stencil `orch-template-exit-relaunch`, rendered by `orchengine.RenderExitRelaunchNote`.
  Its `beam` marker may be blank, so `stencil.FillOptional` is used for it through the extended `fill`.
- Reed's default status-bar buttons gain a `stop` button in the beam group, in the POSIX and Windows templates:
  `lym beam stop {slug}`, behind a confirmation.
  It makes stopping a beam a deliberate act, which is why Ctrl+C twice relaunches a beam's orch instead of stopping the beam.
- `beamSlug` is split out of `orchAgentName` in `orchcli/watch.go` so the relaunch can name the beam.
- The watcher's log lines for a relaunch, and for a restart dropped because its strand was replaced or removed, now tell the two apart.

## Design decisions

- A beam's orch is relaunched, not stopped, when Ctrl+C twice ends it.
  That key sequence is too easy to hit for an act that stops a beam's dobby and its runs.
  Ending a beam goes through its stop button.
- A session that ended within one minute of its launch (`exitRelaunchMinUptime`) is not relaunched, and the watcher ends.
  This keeps a session that cannot stay up from relaunching in a loop.
  A state with no recorded launch time skips this check.
- A failed relaunch ends the watcher and records the reason in the state's `WatcherExit`, as a failed usage-limit restart does.
- A relaunch whose strand was replaced or removed under `start.lock` launches nothing, and the watcher follows the persisted strand.

## To check by hand

- The Ctrl+C-twice relaunch against a live tmux pane was not run end to end; the new tests drive the watcher through fakes.
  Leave a prime's orch and a beam's orch that way and confirm each comes back with the note,
  and that the beam's stop button ends the beam without a relaunch.
- Existing hubs keep their own reed config.
  The new `stop` button reaches a hub only through the shipped default templates, so check that a hub with a customised beam button group still shows it as that hub wants.

## Merge danger

The radius is one word, so it names the watcher, where a mistake costs most.
A mistake in the reed templates would also put a wrong or missing `stop` button on every beam's status bar.

**Door:** two-way
**Blast radius:** orch
