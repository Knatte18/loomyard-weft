# Make a dobby tick judge only the runs that changed

`dobby-tick-judges-all-runs` · Task · enhancement, dobby

Depends on: [`plan-ahead-start`](design-plan-ahead-start.md), [`teardown-logs-kept-pair-removed`](design-teardown-logs-kept-pair-removed.md)

On a busy hub `beam dobby` works in bursts of about 1.2 CPU-s every 7 s, 16 % of a CPU with its children.
One run listing with four runs and two leftover pairs took 1.84 CPU-s and 31 `git` processes.
Every watched change makes a tick judge every run again, load `board.json` several times and open new go-git handles (`gitrepo.New` per read).

Fix idea: judge again only the runs whose files or refs changed, and reuse one repository handle and one board read per tick. Profile first to split the cost.

Evidence: `docs/research/hub-services-cpu-profile.md`.

Since `ce54d6a2f` a tick also runs when a pass the dobby spawned exits, besides watched changes and the probe timer; the design counts that wake.
