# Run the dobby's pushers inside its own process

The dobby started a `lym loom pusher` process for each round window of each run it drove,
and these were most of its direct child process starts.
It now runs every pusher it starts, its passes' included, on a goroutine of its own process.
The board's and the records' pusher starts go there too.
Outside the dobby, a commit or a resume still spawns a pusher process.

Direct child starts per hour:

- Before: 269, of which 161 were pushers, with 13 to 15 runs, on `efe698cce`
  (`docs/research/dobby-pass-wave-followup-004f87.md`).
- After: not measured.
  The dobby's pusher starts fall to zero by construction.
  The rate of its remaining direct children is to be measured after deploy.
  Processes a pusher starts, such as `git`, are now the dobby's direct children.

## Design decisions

- `beamcli.InstallPusherHost` lets lym's root command hand the dobby `loomcli.HostPushersInProcess`,
  so `beamcli` imports no pusher.
  `runpusher.HostInProcess`, `boardengine.InstallHostedBoardPusher` and `fabricengine.InstallHostedPusher`
  redirect the three ways a pusher starts.
- Hosted pushers end with the dobby, unlike detached ones, and an owed push then waits for the target's next start.
  A panic in a pusher's own goroutine is logged and ends that pusher alone.
- A takeover ends no hosted pusher, since that would end the dobby, and no in-process recovery is built.
- The push round window is process-wide, so the dobby's other pushes now wait it too.
- A hosted pusher carries its own pause gate on the context of its records, landing and hand-over pushes.
  A hub pause holds the board's pusher and no other.
  `fabricengine.PushPrimeCodeTip` now takes its pause admission from that context.

## To check

- A stalled hosted pusher is not recovered:
  it keeps its lock, and its target stays unpushed, until the dobby restarts
  (`endHolder` in `internal/runpusher/holder.go`).
  The owed entry says that a restart frees the lock, and no goroutine stacks are captured.
- No test calls `loomcli.HostPushersInProcess` or the install of it in `cmd/lym/main.go`.
  After deploy, check that the dobby starts no `lym loom pusher` process
  and that records and board commits still reach origin.
- A holder record now carries `in_process`.
  A binary from before this change ignores the field,
  so its takeover of a stalled pusher hosted by the prime's dobby would signal and end that dobby.

## Merge danger

**Door:** one-way
**Blast radius:** pushes
