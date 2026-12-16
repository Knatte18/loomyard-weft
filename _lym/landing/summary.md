# Show a machine's runs for its peers, and pass releases on over links

A machine that runs other machines' tests gave its operator no view of that work.
This change adds one in the terminal and one in the browser view.
It also closes two gaps that kept a signed release from travelling on over a peer link, and completes the farm guide.

## What a machine runs for its peers

- The farm server writes a status record, `peer-runs.json`, at every change of the runs that hold its slots.
  Each run carries the sending machine, its hub, the tier, the slot numbers, the start and the sender's expected duration.
- The record lies in `/var/lib/lymfarm-status` on a farm-user machine, where the peer setup script makes the directory.
  In own-user mode it lies in `farm-own-user-status` under the per-user state directory, with mode 0700.
  Every runner masks the directory.
- The record names the server's process and that process's start time, so a reader drops what a killed server left behind.
- `farm watch` renders the record, one row per run.
  It redraws at most once a second and backs off while nothing changes.
  Characters a terminal acts on are stripped, since a peer names its hub and tier itself.
- The `gate-runs` panel shows the same runs on every hub's page, as one group labelled with the sending machine and hub.
  The farm panel lists the peers of the peer record, also on a machine with no farm machine.

## Releases over the links

Release frames already went both ways. Two cases still stopped a release from going on:

- An own-user server never noticed a release that its own machine installed by another way, such as a deploy there.
  It kept running the old build and offered nothing.
  It now follows the machine's release, waits for its runs to end, restarts as the new binary and offers the release.
- A listener dropped one peer's offer while it fetched another peer's, until the first peer connected again.
  The latest offer of each peer now waits its turn.

## Design decisions

- The farm setup script on Windows opens the `lymfarm watch` window, not the peer setup script.
  The peer setup script runs inside the WSL distribution, where starting Windows programs is turned off, so it cannot open one.
- A machine counts as one that only serves when no user of its distribution has a hub in the default state directory.
  A user who moved that directory is not seen, and the machine then gets the window too.
- The status record is replaced whole through a rename and takes no lock.
  The server is its one writer, and a reader of another user may make no lock file in that directory.
- A farm whose peer setup script ran before this change shows no runs until the script runs again.
  The server's log names that step.
- The full glossary already held the **peer** and **farm** lines, so only the core glossary gains a **peer** line.

## Tests

New tests cover the record from grant to rendered rows, the panel's group, the mask in both serving modes,
a waiting offer, and a release that installs on the machine an own-user server serves.
The Windows window step is checked as script text only; no test runs it on Windows.

## Merge danger

**Door:** two-way
**Blast radius:** farm
