---
round: 1
focus:
  - "docs/overview.md, the `lym machine setup` paragraph (near line 1175), which the diff does not touch: does it, and any other description of the verb outside the diff, still hold after this change?"
  - "D1 and D2 at the output: trace `InstallCommands`, `InstallSkipped` and `InstallProblems` from `Setup` through `runSetup` (internal/machinecli/setup.go) and the output package to what the operator reads, with and without a terminal and after an install. Does each reach them, the printed commands included, and do the exit code and the error text's way forward fit a run that lists commands, declined, or left a step failed?"
  - "The gate on installing: `stdioIsTerminal`, `confirmAtTerminal` and `Setup` in internal/machinesetup. Can any path install without a terminal and a typed y or yes, and does what the prompt shows equal what then runs, including the `PATH` each command gets (D2, D3)?"
  - "`RunInstall` (internal/machinesetup/probe.go) as a child-process runner: check it against PATTERN-child-processes and D7, and settle how it behaves with sudo's password prompt, a vendor script that reads stdin or tests for a terminal, its unbounded capture buffer, an interrupt, and the added `PATH` entry overriding the inherited one."
  - "The apt route (`runApt`, `aptCandidates`, `debianUpstream`, `candidateFloor`): does the parse hold on real `apt-cache policy` output (arch-qualified or unknown packages, trimmed first and last lines), do real Debian version strings pass through `toolfloor`'s checks as D3 asks, and is every apt item that ends up uninstalled reported, including after an install command that exited 0?"
  - "Planning and re-check (`planInstall`, `Setup`): the command order and `bin_dir` leads against D3, items sharing a name or a package, a `Report` error after installs already ran, and whether a failed or ineffective step can be reported twice or not at all."
  - "install_test.go against the decision record's acceptance list: is each listed case asserted, not just arranged (non-zero exit while an item is missing, the `bash -o pipefail -c` form, the re-check, tmux below floor), and does the fake's `install` or `aptPolicy` make any case pass whatever the production code does?"
---

Seed pass: no round has been judged.
The entries follow the decision record's D1, D2, D3 and D7, its acceptance criteria, and the files the diff changes.
The first entry comes from a grep for stale "installs nothing" wording.
