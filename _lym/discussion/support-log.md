# Support log — farm-two-machine-builds

## Interview

Autonomous run: no operator answered; every pick below is an auto-pick, listed in the question ledger.

### Turn 1 — exploration

Three explore subagents read the farm's pairing and update path, the deploy tool and `selfexec`, and lym's machine identity and trust records.
Findings that shaped the design:
the farm's build id is the SHA-256 of `lymfarm`, and the farm takes any binary whose hash matches what the same sender named, with no signature;
the listener holds the SSH reverse forward itself and runs outside every tent;
`tools/deploy` builds `lym` with cgo, dynamically linked, and records the deployed commit nowhere;
no signing code exists anywhere in the repository, and no code names a dev machine.
A static build of `lym` on Neve was tried and ran (D2's evidence).

### Turn 2 — design picks

The writer settled the two questions the entry leaves open, what an install replaces (D6) and what a receiver checks (D3, D6),
and the delivery route (D4, D7), each as an auto-pick.

### Turn 3 — lens review

Six forks reviewed the record; every fork returned a report.

- existing-paths 1, bound-breaker 1 (BLOCKING), merged: the start script swaps the farm too — fixed, D5 and the root-cause constraint cover it.
- interactions 1, walkthrough 1 (BLOCKING), merged: after the old-frames migration the farm holds no pin — fixed, the farm takes its pin over `farmwire` from the first linked listener (D4).
- interactions 4, bound-breaker 2, walkthrough 5, merged: the farm's pin flaps with each start, and an unlinked start leaves it undefined — fixed, first-writer pin, `--repin` alone replaces it (D4).
- interactions 2, existing-paths 3, merged: the listener restarts mid-install — fixed, rename `lym` last, install whenever any hash differs, drain held until the lock is released (D6).
- bound-breaker 3: crash between renames strands the machine — fixed, the install condition compares every manifest hash (D6).
- walkthrough 2: the listener drains on a replaced binary rather than re-exec, so D7's start was a no-op — fixed, D7 uses the replacing start; D6 states the drain.
- interactions 3, walkthrough 7, merged: "holds a verified release" undefined against installed files — fixed, defined in D1.
- interactions 5, bound-breaker 7, walkthrough 6, merged: offer order and the farm's serial ambiguous — fixed, offer after the swap, Hello carries running and pending serials (D4).
- existing-paths 2: rollback leaves a stale stored release — fixed, the farm offers only the release it runs and drops a refused one (D4).
- interactions 6, bound-breaker 6, walkthrough 3, merged: the red-first test needed new code — fixed, it uses build A against an unsigned build B.
- interactions 7: no criterion for D7 — fixed, a `tools/deploy` test.
- existing-paths 4: a hand deploy on a linked machine is overwritten — fixed, stated in D6.
- existing-paths 5, bound-breaker 10, merged: listener start refused in a tent — fixed, D7 reports it and the deploy succeeds.
- existing-paths 6: bootstrap may not find the release's `lymfarm` — rejected: the fork did not confirm it, and a listener started on the new build reads its own `lymfarm` at start.
- bound-breaker 4: refused serials outlive a missing pin — fixed, only a failed probe of a verified release is recorded, and `trust` clears the record (D3, D6).
- bound-breaker 5: clock set back — fixed, serial is max of time and last plus one (D1).
- bound-breaker 8: probe bound differs from the farm's — fixed, D6 uses the farm's bound.
- bound-breaker 9: first gate call after an install runs locally — fixed, stated in D7's bound.
- walkthrough 4: plugin target not in the manifest — fixed, the manifest names marketplace, plugin and version (D1).
- board-scope 1 (decision class): dev builds on Neve lose the farm — settled by the board entry's design, which says a machine on another build takes no work from, and sends none to, a machine on the deployed build until it has updated (D5).
- board-scope 2: release pin beside Slack approvals — rejected: no conflict today, and `lym-peer-mesh` is a note that may fold them later.
- board-scope 3: OSL46's link not held when idle — rejected: D7's bound states it, and an idle machine sends the farm no work.
- leanness 1, 2, 3, 5: notes bullet, auto-mode restatements, compliance-only PATTERN constraints, Goal summary — fixed, cut or reduced to pointers.
- leanness 4: dev builds stated twice — fixed, Scope points to D5.
- leanness 6: open risk restated D6 — fixed, reworded to the risk that remains.
- leanness emphasis: down reason not tested — fixed, the red-first test asserts it; receivers as carriers — fixed, stated in D4.

## Rejected alternatives

- Receivers build from source at the deployed commit: avoids the C library question but gives each machine its own binary hashes, against the entry's one build, and needs Go and a checkout on each machine.
- Ship the dynamically linked `lym`: Neve's glibc 2.43 is newer than a stock distribution's, so it would fail to start on such a machine.
- A new SSH link from Neve to each linked machine: OSL46 takes no inbound connection, and the farm's connections already reach every hub that uses the farm.
- Trust the farm token alone, as today's update does: any paired machine, or the farm user, could then install code as the operator's user on every machine.
- The farm's pin set only by the operator's setup script: costs a rerun of the admin script on every farm, and guards nothing a paired machine's start script cannot already replace.
- The farm's pin written by each `lym gate farm start`: the old-frames migration restarts the farm without a start, and starts from machines with different keys would swap the pin back and forth.
- A deploy counter as the serial: lost with Neve's state dir, after which every receiver would refuse the next release.

## Review rounds

_No rounds yet._

## Question ledger

- Auto-pick: the route — the farm carries the release over its existing connections (D4, D7); no new SSH link.
- Auto-pick: what a receiver checks — an ed25519 signature against a key the operator pins by hand on that machine, a serial no lower than the installed one, and the platform (D3, D6).
- Auto-pick: what an install replaces — `lym`, `lymfarm` and the `ly` plugin's cache version directory only; config, stencils, heddle layers and credentials stay (D6).
- Auto-pick: a static `lym` build (D2), resting on the build tried on Neve.
- Auto-pick: the farm's pin taken over `farmwire` from the first linked listener, replaced only by `lym gate farm start --repin` (D4); first written as set by each start, changed after the lens review.
- Auto-pick: dev builds never travel and get no farm runs while the farm runs another build (D5).
- Auto-pick: add the glossary term release (D8).
