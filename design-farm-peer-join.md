# Join Neve and Septim with lym peer join so the farm runs again

`farm-peer-join` · Note · user, farm · done

## Why

The deploy of `eee484f0c` on 2026-12-24 replaced the old pairing with `lym peer join`.
No gate of this hub runs on Septim until both machines have joined; until then the gates run on Neve.
`gate.farm.peers` already names `septim` for this hub.

Run every command from a shell outside any lym session.

## On Neve

```
lym peer join --send
```

## On Septim

1. In WSL, install the new `lym`. In a clone of the loomyard repository, with Go installed:

   ```
   git fetch origin
   git checkout eee484f0c
   ./update-plugins.sh
   ```

2. In WSL, run the join. It prints the scripts to run, and may stop until the Windows script has run:

   ```
   lym peer join --farm-for all
   ```

3. In Windows, run the `lym-farm-setup.cmd` it names. It may restart WSL.
4. In WSL, run the same join again if it stopped, then the peer setup script it prints.

## Done when

`lym peer list` on Neve shows an open link to `septim` with `runs_there` possible.
The guide is `docs/gate-farm.md`, under "Moving machines an earlier build linked".
