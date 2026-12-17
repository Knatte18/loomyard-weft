# A shim value of shuttle.tenting: the git shim with no tenter confinement

## Why

Until now, lym's git shim reached an agent's PATH only while `shuttle.tenting` was on.
So its git rules could not be tried apart from tenter's file and network confinement.
In daily use under tenting most stalls come from git: a refused `push`, `rebase`, `stash` or `--amend`, and commits through the strand broker.
The new value lets a hub run its agents on the shim's git rules first and turn the full tent on later.

## What changes

`shuttle.tenting` now takes `false`, `true` or `shim`.
A hub that sets `false` or `true` reads the same as before, so no reinterpretation ships.
Any other value fails the config load with an error that names the three.
The Go side reads the key as `shuttleengine.TentingSwitch`, and the tenting state gains `TentingShim`.
That state needs a kernel that enforces tenter, as `on` does, because the broker runs the host's git for a forwarded write inside tenter.
On any other kernel, `shim` reads n/a.

With the switch at `shim`, a session's launch and revival run outside tenter.
The pane line goes through `tenting.ShimLine`: an `env` that puts the shim directory first on PATH.
It also sets the shim directory, worktree and code store variables that a tented session gets.
So the shim forwards the session's code-store writes to the strand broker, as it does inside a tent.
`tenting.Unwrap` reads this shape back, so a revival replaces a stored shim wrap and never nests one.
A start at `shim` writes the shim script first and checks the hub's host git policy, as a tented start does.
A missing or unapproved policy refuses the start and names how to install and approve it.

The shim stays a convenience and never the boundary.
Nothing confines a session at `shim`, so a call of the real git by its path skips the shim and writes the store.
The commit hooks run in the session, unconfined.

On reed's status bar and in the hub view, the tenting switch gains a `shim` button between `on` and `off`.
The `tenting-set` click writes `shim` too.
The machine setup report counts a hub at `shim` as needing the kernel items, since its host git runs inside tenter.

## Design decisions

- **The prime and runs kept outside tenter get no shim.**
  The broker runs no git in the prime's checkout, so a shim there would refuse every write.
  Such a session, the orch's included, runs at `shim` as it does with the switch off.
  So does a run whose `Spec` sets `OutsideTenter`.
- **Everything that asks whether tenting is on treats `shim` as off.**
  That covers code lym runs in a worktree, such as test and build commands, and the `lym claude` operator session.
  It also covers creel's mail rules, the broker's start and relaunch, sandbox writes and the dobby's tented checks.
  None of them gets a shim or a tent at `shim`.
- **A change between `false` and `shim` restarts no running session.**
  The restart watch compares only whether a session runs inside tenter.
  The shim reaches a session at its next launch or revival.
  A change between `true` and `shim` restarts the session as before, since that moves it out of tenter or into it.
- **`true` and `false` stay booleans in the file.**
  Spelling the old values as words would have meant a reinterpretation of every hub's file,
  and the sandbox rule that treats only the boolean `true` as most confining keeps working unchanged.

## Tests

- `TestShimLine` pins the rendered line, and new `TestUnwrap` rows read the shim shape back and reject an `env` line with no inner shell.
- `TestRunner_StartsSessionsInTenter` gains shim rows for a launch with the shim, one with no lym binary,
  one where a runner that requires a tenter refuses, and one where a missing host git policy refuses.
- `TestRevivalLine` gains shim rows for a revival with the shim that marks the run untented,
  for the prime and for a run kept outside tenter, which get no shim,
  for no lym binary, with and without the runner requiring one, and for a missing host git policy.
- `TestCodeRunConfinement` pins that a code run at `shim` gets no tenter.
- `TestLoadConfig_TentingOnlyFromTheHubDefault` pins that `shim` loads and that `on` is refused.
- The bar, click binding and bar-word tests cover the third button.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle

The change writes nothing on its own.
Once a hub sets `shim`, a binary built before this change fails to load that hub's shuttle config, so it starts no session there.
Every machine of a hub needs this build before the hub sets `shim`.
