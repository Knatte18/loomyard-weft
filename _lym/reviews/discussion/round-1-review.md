---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:83
    summary: D4 decides the machine block only for the Go and Rust rows; the python, typescript and dotnet rows' programs and routes are left to Plan, and the apt routes the Constraints imply (python3, nodejs 18 with npm, dotnet-sdk-8.0) fail the reasoning that gave Go no route
    fix: "In D4, state each shipped row's block outright, one sentence per row, and correct the D3 rationale \"apt covers ... most rows\" to match. typescript: apt's node lives under /usr, which docs/typescript-hub.md:272-274 says is no toolchain a farm can be sent, and noble's nodejs 18 is past end of life; give node and npm no route but the docs link (the nodejs.org tarball, nvm or fnm), or a shipped user-level install command with its bin_dir, and say which. dotnet: the SDK a hub runs is the one its global.json names (internal/farmlisten/provision.go:63, language.go:210), so apt's dotnet-sdk-8.0 fails a hub pinning a later SDK; decide between no route with the docs link, as for Go, or apt with the stated bound that it serves only an 8.0 global.json. python: the farm toolchain must be a CPython `uv python install` installed (docs/python-hub.md:207-208); decide whether the block names uv alone through its installer and drops python3, or keeps apt python3 with the reason. State for each row how the farm block's system_packages relate to the machine block (for example dotnet's libunwind8 and libicu-dev). Drop from the Constraints' noble list every package no row's block then names."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:62
    summary: The command route's commands are not decided; nothing puts curl or wget on the machine before the vendor scripts are fetched, rustup's non-interactive switch and rustfmt component are unstated, cargo and rustfmt share one installer that would run twice, and what `cargo install cargo-nextest` needs is unstated
    fix: "In D4, write each shipped install command verbatim in the record, as the yaml value it will be: uv's (for example `curl -LsSf https://astral.sh/uv/install.sh | sh`), rustup's with its non-interactive switch and a profile that carries rustfmt (for example `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y --profile default`) and cargo-nextest's (for example `cargo install --locked cargo-nextest`), pinning each from the vendor's install page. In D3, state that the runner runs an install command through `sh -c`, and that programs whose entries name the same command run it once. Add the downloader the commands use (curl, apt `curl`) to lym's own list in D6, or to every row that has an install command, so the apt route installs it before the command route runs; add a row to the install-flow acceptance criterion for two programs sharing one command running it once."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:56
    summary: D3 queries apt for install candidates before `apt-get update`, so on a machine whose package lists are empty or stale every package reads as having no candidate and nothing installs; the acceptance criterion orders the query after the yes, against D1's commands-before-prompt rule
    fix: "In D3, decide the order so candidates are judged on fresh lists and D1's commands are still shown before the prompt: for example, the commands shown are `sudo apt-get update` followed by `sudo apt-get install ... <every missing package>`, and after the update the verb re-queries candidates, drops packages without one from the install and reports them with name and docs link. Pass `-o DPkg::Lock::Timeout=120` to the update as well as the install. Correct the \"answer y\" row of the D1, D2, D3, D7 acceptance criterion to the decided order."
  - id: F4
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:109
    summary: On a new machine the account registry is empty, so D6 checks no Claude account, never checks the `claude` program, and the verb can exit 0 while the Goal's and the survey's logged-in Claude Code need goes unchecked
    fix: "In Scope In and D6, add the `claude` program as one of lym's own items, reported only, with its docs link (Claude Code's install page), and state that an empty registry, as `RegisteredAccounts` returns on a machine with no `~/.claude-account<n>` directory, is a missing item naming `lym claude account register <n>` and the login verb. Add both cases to the D6 acceptance bullet: an empty registry shows the register way forward, and a missing `claude` shows its docs link."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:47
    summary: "D2's bound does not hold as stated: an agent can get a terminal through routes the shell guard does not refuse (a pty from python3 where shuttle.deny_python is false, expect, unbuffer, ssh -t), the command route runs no sudo, and the vendor scripts are fetched and run as they are at run time"
    fix: "Rewrite D2's Bound to state what holds: the apt route needs sudo's password at the operator's terminal; the command route runs only the shipped commands, as the operator's user, and the terminal test is a guard against accidental agent calls, not against an agent that builds a pty. Add that the scripts those commands fetch are vendor code fetched at run time with no checksum, outside lym's bound, which is why each runs only after the operator's yes and as the operator's user. Name in D2 the routes to a pty the shell guard does not refuse, so the bound is explicit."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:63
    summary: D1's first check looks only on PATH and D3 extends PATH only by programs installed this run, so a program an earlier run installed into its bin_dir reads as missing and is installed again, and `cargo install cargo-nextest` finds no cargo when cargo was found only in its bin_dir
    fix: "In D1 and D3, make the presence rule one rule for both checks: a program is present when found on PATH or in its bin_dir, with the new-shell hint when only in its bin_dir. In D3, extend each install command's PATH by the bin_dir of every earlier program in table order that is present in its bin_dir or installed this run. Add a row to the install-flow acceptance criterion: cargo present only in its bin_dir before the run, and the cargo-nextest command run with that bin_dir on PATH."
  - id: F7
    severity: MEDIUM
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:92
    summary: A hub whose config does not load is only a warning, while D1 sets the exit by checked items alone, so a machine whose only hub fails to load can exit 0 with its language and kernel items unchecked
    fix: "In D5, state that a hub whose config does not load makes the verb exit non-zero, naming the load error as its way forward, and add the exit to the \"a hub whose config does not load\" case of the D1, D5 acceptance criterion."
  - id: F8
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:132
    summary: Tool facts the design rests on carry no observed result or pin — uv and Rust having no usable noble package, the installers' target directories and profile edits, the scope of DPkg::Lock::Timeout, and npm as part of nodejs
    fix: "For each such Constraint, state the observed result and its pin: the noble package pages for rustc and cargo (and the version a usable cargo-nextest needs, from its documented MSRV) and the absence of a uv package; uv's and rustup's installation docs for the target directories, the profile edits and the variables that move them (UV_INSTALL_DIR, XDG_BIN_HOME, CARGO_HOME); apt.conf(5) or apt-get's documentation for where DPkg::Lock::Timeout applies. Correct `nodejs 18 with npm` to the two package names it is, or drop it under F1. Drop any fact the pin does not confirm."
  - id: F9
    severity: LOW
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:109
    summary: D6 asks for a new login-status member of the Claude engine, but shuttleengine.RegisteredAccount already carries LoggedIn, filled by RegisteredAccounts, which machinecli already reaches through shuttleengines.AccountKeeper
    fix: "In D6, replace the new login-status member with a read of `RegisteredAccount.LoggedIn` through `shuttleengines.AccountKeeper`, as `registeredAccountNumbers` in internal/machinecli/cli.go does, and correct the support log's Turn 3 line that says no login-status member exists."
  - id: F10
    severity: LOW
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:59
    summary: A below-floor git or tmux joins the apt list even when apt's candidate is itself below the floor, so the operator agrees to an install that leaves the item failing
    fix: "In D3, compare a floor item's apt candidate version with its floor before adding it, and report an item whose candidate is below the floor with the floor and docs link instead of installing it."
  - id: F11
    severity: LOW
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:91
    summary: gate.farm.toolchains is checked only for duplicates at load, so a name that is no row loads, and D5 does not say what the verb does with it
    fix: "In D5, state that a gate.farm.toolchains name that is no row of the shipped table is reported as a warning naming the hub and the name, and the hub's other items go on."
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:37
    summary: D1 says the verb writes no config, but the first RegisteredAccounts read on a machine with no registry file seeds and writes the machine-wide registry, and D1 names no such write
    fix: "In D1, name the machine-wide account registry seed beside githubclient's token cache as the verb's writes."
  - id: F13
    severity: LOW
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:76
    summary: The bin_dir lookup assumes the installers' default directories, so an operator who sets CARGO_HOME, UV_INSTALL_DIR or XDG_BIN_HOME gets a successful install that re-checks as missing
    fix: "In D3 or D4, either run each install command with its installer's directory variable set to the entry's bin_dir, naming the variable in the entry, or state as a bound that a moved install directory reads as missing."
  - id: F14
    severity: LOW
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:165
    summary: The survey covers many gaps and this change acts on one, yet the record does not say which status its preamble takes, so `acted-on` would misstate the open gaps
    fix: "In the acceptance criterion on the survey, state that its status stays `open` and that its outcome and index entry name gap 5 as acted on by this change, with the other gaps open."
---

### [BLOCKING] D4 leaves three rows' blocks undecided, and the implied apt routes break

**Location:** `_lym/discussion/decision-record.md:83`
**Issue:** D4 gives Go no route and names the Rust row's programs. It says nothing of python, typescript or dotnet, and the Constraints list `python3`, `nodejs` 18 with `npm` and `dotnet-sdk-8.0` as the apt route rests on them. The same reasoning that gave Go no route applies to the other rows. `docs/typescript-hub.md:272-274` refuses a system node under `/usr` as a farm toolchain. A worktree's `global.json` picks the dotnet SDK (`internal/farmlisten/provision.go:63`). The Python farm toolchain must be a uv-installed CPython (`docs/python-hub.md:207-208`). Plan would have to make these picks.

### [BLOCKING] The command route's commands and their prerequisites are undecided

**Location:** `_lym/discussion/decision-record.md:62`
**Issue:** The Constraints name only the two script URLs. No decision gives the downloader that fetches them, rustup's `-y`, a profile that carries rustfmt, `--locked` for cargo-nextest, or the shell that runs a pipeline. `cargo` and `rustfmt` share one installer, and D3 runs it once per program. On a fresh machine without curl, every install command fails after the apt step.

### [MEDIUM] apt candidates are queried before the update

**Location:** `_lym/discussion/decision-record.md:56`
**Issue:** The query reads lists that the later `apt-get update` would refresh. On an image with empty lists nothing installs. The acceptance criterion orders the query after the yes, but D1 shows the commands before the prompt, so the two disagree.

### [MEDIUM] A new machine gets no Claude check

**Location:** `_lym/discussion/decision-record.md:109`
**Issue:** `RegisteredAccounts` lists only numbered account directories (`claudeengine/accountregistry.go:133-178`). A fresh machine therefore has none, and the `claude` program itself is no item. The survey's gap 5 and `docs/getting-started.md` both name a logged-in Claude Code as a need.

### [MEDIUM] D2's bound overstates what the terminal test keeps out

**Location:** `_lym/discussion/decision-record.md:47`
**Issue:** The shell guard refuses raw tmux and script. A Python hub's preset turns `shuttle.deny_python` off (`languages.yaml:203`), so an agent there can open a pty with python's `pty` module, and expect and unbuffer give one too. The command route then runs with no sudo password between the agent and the vendor scripts. Those scripts are fetched at run time, and the bound does not cover what they do.

### [MEDIUM] The presence rule and the PATH extension cover different programs

**Location:** `_lym/discussion/decision-record.md:63`
**Issue:** The first check looks only on `PATH`, and the re-check also looks in `bin_dir`. `PATH` gains only the `bin_dir`s of this run's installs. A re-run in an old shell therefore re-installs cargo or fails the cargo-nextest install.

### [MEDIUM] An unloadable hub can leave the exit at 0

**Location:** `_lym/discussion/decision-record.md:92`
**Issue:** D5 makes an unloadable hub a warning. D1 sets the exit only by checked items, so the hub's unchecked items never count toward it.

### [MEDIUM] Tool facts in the Constraints are unpinned

**Location:** `_lym/discussion/decision-record.md:132`
**Issue:** The record gives no source or observed result for "no apt package at a usable version" for uv and Rust, for the installers' directories and profile edits, or for where `DPkg::Lock::Timeout` applies. The noble versions cite packages.ubuntu.com, but `npm` is its own package, not part of `nodejs`. The tenter exports hold, per `tenter@v0.5.0/tenter/facade.go:319-335`.

### [LOW] The login-status member already exists

**Location:** `_lym/discussion/decision-record.md:109`
**Issue:** `RegisteredAccount.LoggedIn` is filled by `RegisteredAccounts` (`accountregistry.go:306-318`), and `internal/machinecli/cli.go:143-157` already reads the registry through the keeper.

### [LOW] A below-floor candidate is still installed

**Location:** `_lym/discussion/decision-record.md:59`
**Issue:** On a release whose apt git is below the floor, the operator agrees to an install that leaves the item failing.

### [LOW] A toolchains entry that is no row is unhandled

**Location:** `_lym/discussion/decision-record.md:91`
**Issue:** `internal/gateslot/config.go:521-525` checks the list only for duplicates.

### [LOW] D1 omits the account registry seed write

**Location:** `_lym/discussion/decision-record.md:37`
**Issue:** The first registry read on a machine without one writes the registry. D1 says the verb writes no config.

### [LOW] Installer directory variables move the bin_dir

**Location:** `_lym/discussion/decision-record.md:76`
**Issue:** With `CARGO_HOME`, `UV_INSTALL_DIR` or `XDG_BIN_HOME` set, the installers write elsewhere, and the re-check reads the program as missing.

### [LOW] The survey's status after acting on one gap is undecided

**Location:** `_lym/discussion/decision-record.md:165`
**Issue:** `PATTERN-research-preamble` requires the preamble update, but `acted-on` would mark the survey's open gaps as done.

## Rejected

- Interactions F3, rustup's installer running twice for cargo and rustfmt: kept, merged into F2.
- Bound-breaker 8, the lock timeout missing on `apt-get update`: kept, merged into F3's fix and F8's pin.
- Walkthrough 6 and 7, the typescript and dotnet rows: kept, merged into F1.

## Focus notes

- D5 with no live hub, or before the first clone: the verb checks lym's own items plus the `--language` rows. That is not a defect. A `gate.scoper` that names no row fails the hub's config load (`internal/gateslot/config.go:492-493`), which lands on D5's warning path; F7 covers its exit. A `gate.farm.toolchains` name that is no row is F11. Reading only the prime's config is a stated bound and holds for both the language items and the kernel items.
- Acceptance criteria: each behaviour the Decisions rest a claim on has a test intent and tier or a `Review:` line, except the new rows F2, F4 and F6 add to their fixes. No criterion asks for a test per case.
