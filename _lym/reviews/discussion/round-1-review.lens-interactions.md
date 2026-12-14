```yaml
lens: interactions
outcome: reported
```

Interactions lens: check each pair of decisions that act on the same state, then check the acceptance criteria and constraints against the decisions they touch.

Pairs checked:
- D1 shows exact commands before the prompt × D3 apt candidate query, then `apt-get update` after the yes: broken (F1).
- D1 initial check × D3 post-install `bin_dir` lookup: broken (F2).
- D3 command route `PATH` extension (installed-this-run only) × D3 present-by-`bin_dir` rule: broken (F2).
- D3 "each program whose entry names an `install` command runs it" × D4 Rust row (`cargo` and `rustfmt` both through rustup's installer): broken (F3).
- D5 unloadable-hub warning × D1 non-zero-exit rule: broken (F4).
- D3 command route (vendor scripts fetched at run time) × D6 lym's own apt list and D4 rows: broken (F5).
- D3 apt failure leaves the command route running × D4 `cargo-nextest` build needing a C compiler from D6's apt list: held. The failure is reported, and the result names the command.
- D2 bound (shipped table only; `--language` only selects rows) × D5 hub config selecting rows: held. Config selects only shipped rows.
- D5 prime-only `shuttle.tenting` × D1 "turn `shuttle.tenting` off for that hub" way out: held, stated as a bound.
- D6 token read through `githubclient` (may run `gh auth token`) × D3 installing `gh` × D7 seams: held. Before the install the token reads missing; the re-check reads again.
- D6 git/tmux floor via `toolfloor.CheckGit`/`CheckTmux` × D3 below-floor joins apt: held. An unparsed line is admitted per `internal/toolfloor/doc.go`.
- D3 no `apt-get` × D1 prompt only when an item has a route: held.
- D4 parser accepts a row without the block × D5 reading a hub's row × the shipped-table test: held.
- D1 exit non-zero for refused × D6 refusal with its way forward: held.
- Constraint (no row program spelled in Go; named constants) × D6 lym's own list: held.
- AC "answer `y`" step order × D1/D3: broken, evidence for F1.
- AC D1/D5 report test × D5 warning × D1 exit: no exit stated, evidence for F4.

Findings:

F1 — MEDIUM, design. Location: `decision-record.md` D3, apt route, and D1; also AC bullet "D1, D2, D3, D7".
The candidate query runs against the apt lists as they were before `apt-get update`.
D1 requires the exact commands to be shown before `Install? [y/N]`, so the candidate set, and with it the `apt-get install` line, is fixed before the yes.
D3 runs `sudo apt-get update` only after the yes.
On a fresh install whose package lists are stale or empty, packages that the update would make available read as having no candidate. They are reported with a docs link and left out of the install, which defeats the verb on the machine it exists for.
The AC lists the candidate query after the answer `y`, which contradicts D1's commands-before-prompt rule.
Evidence: `decision-record.md:31`, `:56-58`, `:155`.

F2 — MEDIUM, design. Location: D1 check and D3 lookup and `PATH` rule.
D1's first check finds programs on `PATH`; only the post-install lookup also searches `bin_dir`.
So a program installed by an earlier run, in a shell whose `PATH` lacks `~/.cargo/bin` or `~/.local/bin`, reads as missing on every re-run. Its vendor installer runs again, and the exit stays non-zero, unless the operator follows the new-shell hint, which the first check never gives.
In the same state, `cargo` sits only in its `bin_dir` and is not installed in this run. D3 extends `PATH` only by the `bin_dir` of programs installed in this run, so `cargo install cargo-nextest` finds no `cargo`.
The present-by-`bin_dir` rule and the `PATH`-extension rule cover different program sets.
Evidence: `decision-record.md:30`, `:63`, `:67-68`.

F3 — LOW, design. Location: D3 command route × D4 Rust row.
D4 gives `cargo` and `rustfmt` the same rustup installer. D3 runs the `install` command once per missing program, and D5 merges items by program, not by command.
On a fresh machine rustup's installer therefore runs twice.
Nothing says that programs sharing one command run it once, or that the second install's re-check reads the first install's `bin_dir`.
Evidence: `decision-record.md:62`, `:83`, `:93`.

F4 — MEDIUM, consistency. Location: D5 unloadable hub × D1 exit rule; AC "D1, D5".
D1 makes the exit non-zero only while a checked item is missing, below its floor or refused.
D5 turns a hub whose config does not load into a warning that its programs and kernel items went unchecked.
A machine whose only live hub fails to load therefore checks no language or kernel item and can exit 0. That is a pass while the items it was meant to judge went unchecked.
The AC for D1 and D5 asserts the warning but no exit.
Evidence: `decision-record.md:33`, `:92`, `:150-151`.

F5 — MEDIUM, design. Location: D3 command route × D6 lym's own list and the D4 row blocks.
The command route runs vendor installers fetched at run time: `https://astral.sh/uv/install.sh` and `https://sh.rustup.rs`, per the Constraints.
No decision puts their downloader (curl or wget) on lym's own list or on a row's apt list, so no install puts it ahead of the command route.
Where the downloader is absent, every install command fails after the apt step, and the record names no item that reports why.
Evidence: `decision-record.md:62-63`, `:101-102`, `:132`.

Tool calls: none.
Throwaway repositories created: none.
