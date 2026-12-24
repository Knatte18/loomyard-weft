# Record a WSL machine's role on its one join

On a WSL machine whose Windows script had not run, `peer join` wrote the script, recorded nothing and asked for the same join again.
One join is now enough:

- The join records the role on its yes, writes the scripts and starts nothing.
- Both forms of the Windows script end with `peer start`, which starts the peer service.
  Before, only a farm's script did.
- While the farm does not run, the farm window names the first missing step:
  the join, the farm role, or the setup script with its command.
- The Windows script keeps a `memory` value already set in `.wslconfig`.
  It prints what the farm would like when that value is smaller or cannot be read.
  It sets a value only where the key is missing.

## Design decisions

- **Named machines still need a second join.**
  `--farm-for` or `--trust-orch` naming a machine that is not linked cannot bind the name to a key before the tailnet is readable.
  Recording the name for a later connection to fill would let an exchange widen a role, so that join records nothing and says why.
  `--farm-for all` is not affected, and neither is the machine that an `--ssh` join links.
- **No release key is pinned by such a join**, since it can ask no machine for one.
  A machine that trusts no key pins one with `machine release trust` or a later join.
- **`WindowsSetupRevision` stays at 4**, so machines already set up are not asked to run the script again.
- **A small `memory` value gives a smaller RAM root**, which keeps its least size of 16 GB.
  A root size set with `peer ram-root` above the memory WSL has still fails the script, with the way to fix it.

## Not run

The changed PowerShell and batch lines were not run on a Windows host; the tests check only the script's text.
To check by hand: run the farm script once with `memory=32GB` set and once with the key missing.

## Merge danger

**Door:** two-way
**Blast radius:** peering
