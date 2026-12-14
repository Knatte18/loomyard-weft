# Add lym machine setup reporting what this machine lacks for lym and its hubs

`machine-setup-report` · Task · feature, cli, gate, git, pattern · running · Code-Burler-Review

Decision record: [Sketch](decision-machine-setup-report.md)

Filed from the Sketch `machine-setup-helper`.

Takes: D1's check and report steps: every item checked, one line per item (present, missing or below its floor) with the hubs that need it and its fix, presence by PATH or bin_dir plus the probe, the new-shell hint for a program found only in its bin_dir, the non-zero exit while any item is missing, below its floor or refused or any live hub's config does not load, --language repeatable and an unknown row refused naming the rows, the operator audience, and the only writes being githubclient's token cache and the account registry's first-read seed. D4 whole: the machine block on every shipped row as D4 lists it, the parser refusals, a row without the block accepted, the tier0 shipped-table test; the Debian package-name pattern moves from internal/gatecli/farmssh.go into internal/langtable, which farmSetupPackages then calls, since langtable is a leaf that may not import gatecli (pattern/PATTERN-language-table.md). D5 whole: live hubs from hubregistry, each prime's gate and shuttle config through configengine (machinecli's primeOfHub and hubgeom.OwnSettingDirs), the scoper row plus each gate.farm.toolchains row, an unknown toolchain name a warning, a hub whose config does not load reported and the others going on, one item per program listing every hub. D6's checks: lym's own named list (git and tmux by toolfloor.CheckGit and CheckTmux, cc, gh, curl only when a checked program has an install command), and the five report-only items through githubclient's new exported token reader, shuttleengines.AccountKeeper and tenter's LandlockABI, CheckKernel and CheckLegacyTIOCSTI. D7's runner rule for the version probes and probes this part starts: one runner in internal/machinesetup that logs spawn and end through internal/logger and waits, and every outside read a seam of the verb's deps; the machine-setup-install part carries D7 as a decision with its criterion.
Delivers: lym machine setup that reports every item and exits non-zero while one is missing, with no install yet; the machine block on every shipped language row; the shared Debian package-name check; githubclient's exported token reader; PATTERN-cli-cobra's background naming internal/machinesetup among machinecli's callees; cmd/lym's sandbox-coverage exemption for machine naming the new verb.
Exports: langtable's machine block types, Row field and Debian package-name check: called by internal/machinesetup's report in this part and by langtable's parser and gatecli's farmSetupPackages in this part. githubclient's exported token reader: called by machinecli's productionDeps in this part. internal/machinesetup's report entry and deps: called by the setup verb in internal/machinecli in this part. The setup verb under lym machine: mounted by machinecli.Command in this part.

The part changes these packages:

- internal/langtable (about 280 changed lines)
- internal/gatecli (about 10 changed lines)
- internal/githubclient (about 40 changed lines)
- internal/machinesetup (about 900 changed lines)
- internal/machinecli (about 140 changed lines)
- cmd/lym (about 3 changed lines)
- pattern (about 4 changed lines)
