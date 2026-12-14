# Let lym machine setup install what is missing after a yes at a terminal

`machine-setup-install` · Task · feature, cli, docs

Decision record: [Sketch](decision-machine-setup-install.md)

Depends on: [`machine-setup-report`](design-machine-setup-report.md)

Filed from the Sketch `machine-setup-helper`.

Takes: machine-setup-report's verb, report, items, runner and deps. D1's install steps: when any item is missing or below its floor and has an install route, show the commands and the apt install naming the most it may install, ask Install? [y/N], run them on yes, then check every item again and print the result. D2 whole: install only with stdin and stdout a terminal and a typed y or yes, no flag skips the prompt, without a terminal print the commands and install nothing; the terminal test and prompt are deps seams. D3 whole: the apt route first (update, the candidate query, one install of every package with a candidate, below-floor git or tmux joining and a below-floor candidate left out with its floor, no install with none left, no apt-get reported only), then the command route through bash -o pipefail -c in table order with PATH led by every earlier install entry's bin_dir, failures reported with command and docs link and the next step still running, a program still missing after exit 0 reported with the command's output and the directory variables; D6's apt items (git, tmux, cc via build-essential, gh, curl) install through this apt route. D7 as a decision: every apt-get call and install command through the runner, the terminal, prompt and installs seams of the verb's deps.
Delivers: lym machine setup that installs what is missing after the operator's yes at a terminal and re-checks; docs/getting-started.md naming the verb; the survey's preamble and docs/research/README.md index entry naming gap 5 as acted on; the internal/machinecli package doc naming the setup verb and its terminal gate.
Exports: internal/machinesetup's install flow and its terminal, prompt and install deps seams: called by the report entry in internal/machinesetup and wired by machinecli's productionDeps in this part.

The part changes these packages:

- internal/machinesetup (about 850 changed lines)
- internal/machinecli (about 50 changed lines)
- docs (about 10 changed lines)
- docs/research (about 8 changed lines)
