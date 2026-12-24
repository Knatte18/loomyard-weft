# Record a WSL machine's role on its one `lym peer join`

On a new WSL machine with no tailscale of its own, outside own-user mode, `lym peer join` wrote the setup scripts, recorded no role and had to be run again after them.
Meanwhile the farm window did not say what was missing,
and the Windows script raised a `memory` value the operator had set in `.wslconfig`.

## What changes

- **One join.** Where the distribution cannot read the tailnet until the Windows script has run,
  the join now records the role on its yes, writes the scripts and starts nothing.
  The Windows script ends by running `lym peer start`, on a machine with or without a farm role,
  so no second join is needed.
- **The farm view.** While the farm does not run, `lym farm watch` and the farm window name the missing step:
  the join, the farm role or a setup step.
- **Memory.** The Windows script keeps any `memory` that is set in `.wslconfig`.
  It prints what the farm would like when the value is smaller than that or cannot be read.
  It still sets `memory` where none is set and WSL's default is too small.
- **`lym peer list`.** While no Windows script feeds the tailnet status, it points to `lym peer start`, which writes the script.
- A relay integration test in `lymnet/peerservice` had two races in its setup, which are fixed with no assertion changed.

## Design decisions

- A join before the Windows script asks no machine who it is.
  On a machine that trusts no release key it therefore pins none unless a machine it links over SSH names one,
  and the result says how to pin one.
- Such a join never records a bare machine name for a later exchange to fill, since no exchange may widen a role.
  A join over SSH that names a further unlinked machine is refused and says to leave that name out.
  `--farm-for all` needs no name and is recorded at once.

## To check by hand

- The changed PowerShell and batch lines in `lymnet/peerengine/windowssetup.go` have not been run.
  Run the generated script on a Windows host, with `memory` unset, set below the target and set in bytes,
  and check that `lym peer start` runs at its end, also from the script of a machine with no farm role.
- `internal/peercli/join.go`: a join awaiting the Windows script, with no SSH destination,
  whose `--farm-for` or `--trust-orch` names a machine that is not linked, records nothing,
  not even `--send` or `--slots`, and asks for the same join after the script.
- `pattern/PATTERN-peer-join.md`: check that the new exception to "a join asks the tailnet before its question"
  matches what `runJoin` does.
- `docs/gate-farm.md`, "Settings the Windows script leaves alone": check that it matches the script,
  which no longer raises a `memory` that is set.

## Merge danger

**Door:** two-way
**Blast radius:** peering
