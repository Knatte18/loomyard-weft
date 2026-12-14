```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: each decision run on one concrete case and checked against its own stated purpose.

**List**

- D1, presence and exit. Case: a new machine with cargo only in `~/.cargo/bin` and no account directory. The bin_dir hint shows, the empty registry is a missing item, and the exit is non-zero. Purpose met.
- D1 and D4, presence of a program with no install route. Case: a Go hub where go 1.22 is on PATH and go.mod asks for 1.24. The same holds for a TypeScript hub with apt's node under `/usr` and a dotnet hub with apt's 8.0 SDK while global.json names 9. Each reads present and the verb can exit 0. Purpose missed.
- D2, the terminal gate. Case: an agent's Bash call with no terminal. The verb prints the commands and installs nothing. Purpose met.
- D3, apt route. Case: a fresh noble machine with empty lists and no curl. The update runs, then the candidate query, then an install that includes curl. Purpose met.
- D3, apt route then command route after the apt step fails. Case: wrong sudo password, so curl is never installed, then the uv command runs. `curl … | sh` exits 0, uv stays missing, and the report blames the installer directory variables. Purpose missed.
- D3 and D4, rust chain. Case: apt's cargo 1.75 on PATH and no rustup. cargo reads present, so rustup's installer never runs. `rustup component add rustfmt` then fails, and `cargo install --locked cargo-nextest` runs on cargo 1.75. Purpose missed.
- D5, hub reads. Case: two hubs, one whose config does not load. The other hub's items stay, the warning names what went unchecked, and the exit is non-zero. Purpose met.
- D6, report-only items. Case: no `~/.claude-account&lt;n&gt;` and no `claude` program. Both are missing items with a way forward, and the exit is non-zero. Purpose met.
- D7, deps seams. Case: the install-flow test with a fake runner. No real process starts. Purpose met.

**Findings**

1. MEDIUM, design, `_lym/discussion/decision-record.md:83`
   - Summary: a failed download in a `curl … | sh` install command reads as success.
     - The command runs through `sh -c` with no pipefail, so the pipeline's status is the status of `sh` reading empty input, which is 0.
     - This happens when curl is missing because the apt step failed, which D3 says still lets the command route run. It also happens when the download fails.
     - The program then reads as missing, and D3 reports the installer directory variables as the likely cause instead of the failed download.
   - Evidence:
     - `decision-record.md:83`, `:87-89`, `:119` and `:125`.
     - Observed here: `sh -c 'nonexistent-downloader-xyz -sSf https://example.invalid | sh; echo "exit=$?"'` printed `sh: 1: nonexistent-downloader-xyz: not found` then `exit=0`. `/bin/sh` is dash 0.5.12-12ubuntu3.
   - Fix direction: either run install commands under a shell with pipefail, or skip and report a curl-piped command while curl is absent. Then correct the "still missing after success" diagnosis.

2. MEDIUM, design, `_lym/discussion/decision-record.md:84`
   - Summary: D3's claim that rustup's cargo serves the cargo-nextest install fails on a machine with apt's cargo on PATH and no rustup.
     - Under D1's presence rule (`:34`), cargo reads present, so rustup's installer never runs.
     - `rustup component add rustfmt` then runs with no rustup and fails.
     - `cargo install --locked cargo-nextest` gets no `.cargo/bin` on its PATH, because cargo is not in its bin_dir. It therefore runs apt's cargo 1.75, which the Constraints say cannot build cargo-nextest.
   - Evidence: `decision-record.md:34`, `:84-85`, `:125-127` and `:189-191`.

3. MEDIUM, design, `_lym/discussion/decision-record.md:34` (D4 at `:112-124`)
   - Summary: for a program with no install route, presence is "on PATH", so a toolchain the hub rejects reads present and the verb can exit 0.
     - Go older than go.mod: the gate runs with `GOTOOLCHAIN=local`.
     - A system node under `/usr`: no farm toolchain.
     - An SDK other than the one global.json names.
     - D4 cites these same facts as its reasons for giving no route, but the check does not judge them and no bound states that it does not.
   - Evidence:
     - `decision-record.md:34` and `:112-124`.
     - `docs/typescript-hub.md:273-274`.
     - `internal/farmlisten/provision.go:63`.
     - `internal/farmlisten/language.go:210`.

4. LOW, design, `_lym/discussion/decision-record.md:150`
   - Summary: curl is an item whenever a checked program has an install command, even when that program is already present.
     - Case: a Python hub whose uv is already in `.local/bin` and a machine without curl.
     - curl reads missing, the exit is non-zero, and curl is offered for install although no command will run.
   - Evidence: `decision-record.md:150` and `:83`.

**Tool calls**

- Ran `sh -c` with a missing downloader piped into `sh`, and read the `/bin/sh` target and dash version. My context held no observed pipeline exit status for the shell D3 names.

No throwaway repository created.
