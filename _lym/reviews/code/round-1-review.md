---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1175
    summary: The overview's entry for lym machine setup still says the verb installs nothing, which the diff makes false.
    fix: "In docs/overview.md, rewrite the `lym machine setup` sentence at lines 1174-1175. Keep its first clause (reports what this machine lacks, one line per item with the hubs that need it and its fix). Replace `it installs nothing (internal/machinesetup)` with wording that says it shows the commands that install what has a route, runs them only at a terminal after the operator answers y or yes, then checks every item again, and exits non-zero while an item of that check is missing, below its floor or refused (`internal/machinesetup`). Leave the `✅ Implemented` line as it is."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/machinesetup/install.go#Setup
    summary: When the re-check Report fails after installs ran, Setup returns an empty Result and runSetup prints only the error, so the operator loses which steps ran and which failed.
    fix: "In internal/machinesetup/install.go, in Setup, when the second `Report(d, req)` fails, return `Result{Items: []Item{}, InstallCommands: commands, Installed: true, InstallProblems: slices.Concat(plan.problems, problems, commandProblems)}` together with the wrapped error, in place of `Result{}`. Update Setup's doc comment to say that on that error the result holds the install's commands and problems and no items. In internal/machinecli/setup.go, in runSetup, on a Setup error call `output.ErrFields(out, \"lym machine setup: \"+err.Error(), map[string]any{\"setup\": result})` instead of `output.Err`, so the install fields reach the operator. The first Report's refusal still returns `Result{}`, which ErrFields prints as an empty setup object; that is acceptable. Unverified: no test reaches the re-check error today, and the fake machine has no seam that fails LiveHubs on the second call only."
---

## Review

The diff makes the change the decision record's Goal asks for:
the report is followed by an install that runs only at a terminal after `y` or `yes`;
the apt route runs first (update, candidate query, one install, below-floor candidates left out and reported);
the command route runs through `bash -o pipefail -c` in table order with the `bin_dir` lead on `PATH`;
and every item is checked again after the install.
The getting-started paragraph, the survey preamble and index entry, and the `internal/machinecli` package doc all land as the Delivers line asks.
The code-scope lens traced every change to a goal point and found no unrequested scope.

Focus entries, each settled:

- `docs/overview.md`: stale, raised as F1. `docs/languages.md:120` ("`lym machine setup` checks them") is still true and is not raised.
- Output path: `runSetup` puts the whole `Result` under `setup` in the envelope, and the readable summary renders its fields generically, so the commands, the skip reason and the problems reach the operator with and without a terminal.
  The exit code comes from `Complete()` over the re-check's items.
  The error's way forward ("apply each item's fix ... then run lym machine setup again") fits a declined run, a run without a terminal (whose `install_skipped` names its own way forward) and a run with a failed step.
  The one gap is the re-check error, F2.
- The gate: `Setup` reaches `d.Install` only after `d.Terminal()` holds and `d.Confirm` returns a yes; no other path calls the installs.
  The prompt shows the apt update and install and each command verbatim.
  The `PATH` lead is not shown, which D3 does not ask for.
- `RunInstall`: it logs the spawn and end through the logger and waits through `cmd.Run`, which satisfies `PATTERN-child-processes`; it is no run's process, so `runproc` does not apply.
  sudo reads its password from the terminal. Stdout is a pipe, so a vendor script that checks for a terminal sees none, and the shipped installers run non-interactively (`-y`).
  lym traps no SIGINT, so Ctrl-C ends lym and the step together.
  `exec` keeps the last duplicate `PATH`, so the added entry overrides the inherited one.
- The apt route: the correctness lens ran `apt-cache policy` on this host; the parse holds for known and unknown packages. `debianUpstream` strips epoch and revision correctly for noble's git and tmux versions.
- Planning: `Names()` is file order, so the steps follow table order; a failed step is not in `outputs`, so it is never reported twice.
- Tests: every acceptance case is asserted, not only arranged. The calls list pins the `bash -o pipefail -c` form and the `PATH`. `wantComplete` pins the non-zero exit without a terminal. The re-check states are asserted. The fake's `install` only changes the machine the re-check reads, so the assertions on calls and states do not pass whatever the production code does.

### [MEDIUM] The overview still says the verb installs nothing

**Location:** docs/overview.md:1175

**Issue:** The overview's description of `lym machine setup` ends with "it installs nothing (`internal/machinesetup`)". After this diff the verb installs after a yes at a terminal. The overview now contradicts the verb's help, both package docs and docs/getting-started.md, all of which the diff updated.

### [LOW] A failed re-check drops the install's outcome

**Location:** internal/machinesetup/install.go#Setup

**Issue:** After `runApt` and `runCommands` have run, `Setup` calls `Report` again. If that fails (the record of hubs or the home directory no longer reads), it returns `Result{}` and the error. `runSetup` prints only `lym machine setup: check again after the install: ...`. The operator does not learn which commands ran, which failed, or with what docs link, although the installs changed the machine.

## Rejected

- Correctness lens finding 2: an apt item still missing after an `apt-get install` that exited 0 gets no install problem. D3's "still missing after its install command exited 0" clause is about the command route. The re-check's item line still reports the apt item missing, with its fix and docs link. Nothing the answer key asks for is left out.
- Correctness lens finding 3 (NIT): `RunInstall` buffers a step's whole output before cutting the tail. A step's output is what an installer prints, at most a few megabytes for a `cargo install`. That is no defect in a run the operator watches.
