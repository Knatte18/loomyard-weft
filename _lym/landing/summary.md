# Push to a rescue branch when origin cannot take a run's branch

A pair's branch that diverged from origin, or that origin ended, used to pause the run and stop its pushes.
Work off origin can be lost, so the pusher now keeps sending it there.

## What changes

- When origin moved a pair's own branch past the local tip, rewound it, rewrote it or no longer has it,
  or ended the run while the parent lacks its work, the pusher pushes the tips of both the code and the records branch
  to `rescue/<branch>/<UTC time>` branches on origin.
- It pushes them again on each attempt, fast-forward only, until origin takes the branches.
  It never forces and never moves the run's own branch, and it does not pause the run.
- The orch is alarmed once per rescue branch opened, with the branch's name and the way to settle the divergence.
  A rescue that fails without opening a branch alarms once per divergence.
  One deferred by an unreachable origin or a held teardown lock alarms no one.
- A pause of the hub no longer holds any pusher but the board's,
  except that it holds the start of a pair's pusher when the pre-push check stopped that pair's last one.
- A recorded `not_fast_forward`, `rewound` or `gone` refusal no longer stops a pair's pusher, a beam pair's included.
  A landing still reads every refusal class on its parent.
- The push ledger entry gains a `rescues` field, cleared once a push lands or the entry reads level.

## Design decisions

- The check before the pusher's push stops it only when another machine owns the run.
  Any other stop that names nothing to rescue pauses the run and still lets the push go.
- Both sides are rescued even when only one diverged, so the side origin could still take also reaches it,
  on a rescue branch rather than on its own branch.
- The pull request record's push and PR-Review's task push do not rescue.
  On an ended run or a diverged own branch they stop without pausing, and the pusher rescues the tips.
  On any other branch stop they still pause.
- A parent target whose branch is rescued still has its landings settled, with nothing pushed to the branch.
- Non-board pushers pass every pause of the hub at the pause gate, a hibernate's included.
  A push in flight is marked, so hibernate waits it out.
  One started between hibernate's confirmation and the suspend may be cut, and is retried after wake.
  Holding pushers under the hibernate's entry was rejected:
  a wake with `resume_on_wake` false keeps that entry live and would hold pushes indefinitely.

## Where a pusher still declines to push

| Case | How the commits reach origin |
|---|---|
| Bolt hold of the run | The hold's hand-over pushes the run's tips, or the hold lifts and the pusher starts again. |
| Hand-over mark, or another machine owns the run | The run belongs to another machine, which pushes it. `lym adopt` takes it back. This machine's later commits are not pushed meanwhile. |
| Another pusher holds the target's lock | That pusher pushes it. |
| The worktree is gone | There is nothing left to push from; a removal archives the tips. |
| A pair's refused push of any class other than the three above | Not pushed until the record's way forward runs. |
| A refused push of any class, the three included, for the prime's, the landing target's or the board's pusher | Not pushed until the record's way forward runs. These pushers rescue nothing, so a diverged branch of theirs still halts its pushes. |
| A pause of the hub, for the board's pusher | Not pushed until the pause lifts. |
| A parent push while another machine owns the parent or a carried run | Not pushed; the push is refused and recorded. |
| A push failure that is not retried, or a failed pause or check read | The pusher ends; the commits wait for the next start. |
| A pause of the run or of the hub, when the check stopped the pair's last pusher | Not pushed until the pause lifts. |
| `FABRIC_SKIP_GIT` or `FABRIC_SKIP_PUSH` set | Not pushed, by request. |

The rows that say "not pushed" or "wait" keep no copy on origin; judge whether each is acceptable.

## To check by hand

- The untested pair branch of `parentPushState` in `internal/loomcli/landingdeps.go`:
  it keeps a landing seeing every refusal of a beam parent,
  now that `TargetRefused` in `internal/runpusher/targetreads.go` lets beam pairs be rescued like other pairs.
- The pause gate exemption passing a hibernate's pause (`exemptPusherFromPauseGate` in `internal/loomcli/pusher.go`):
  confirm the trade-off above. No test catches removal of the helper's call in the pusher verb.
- Which stops of the checks other than the pusher's still pause the run (`guard` in `internal/loomcli/prepush.go`):
  they stop without pausing on a rescuable divergence. Confirm that the remaining pauses are intended.
- `settleBesideRescue` in `internal/runpusher/run.go`: look at it closely, as it settles landings while the branch is diverged.
- A rescue branch kept while origin's head changes again posts no new alarm.
  A ledger write that keeps failing opens a new rescue branch, with its alarm, on every attempt.
- `TestDobby_ReexecsOntoAReplacedBinary` once left a `lym loom pusher` process running, failing a `beamcli` run
  outside any test. Two later runs passed; the cause is unknown.
- Nothing removes rescue branches from origin; delete them once the divergence is settled.

## Merge danger

**Door:** one-way
**Blast radius:** pusher
