```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: I challenged the reviewer's proposals that the fixer carried out as proposed (F1, F2, F3).

1. **MEDIUM**: decision-record D4 rust bullet ("The row names `rustup`, not `cargo`…") and D3's `PATH` sentence. Moving presence from `cargo` to `rustup` brings back F1's failure one level up, for a machine with apt's `rustup`.
   - The case: on this machine, `apt-cache policy rustup` shows a candidate, `rustup` 1.27.1-8 in universe (the archive here is resolute).
   - An operator who installed that package has `/usr/bin/rustup` on `PATH`, so D1 reads `rustup` present and rustup-init never runs.
   - D3 puts `.cargo/bin` ahead of `PATH` only for a program "present in its `bin_dir` or installed this run". This program is neither, so `.cargo/bin` is never added.
   - `cargo install --locked cargo-nextest` then runs on whatever `cargo` is on `PATH`, apt's 1.75 included. That fails on every rerun, the same symptom F1 named.
   - The record states no bound for a `rustup` found outside its `bin_dir`.
   - Evidence: D3 "each with `PATH` led by the `bin_dir` of every earlier program … that is present in its `bin_dir` or was installed this run"; D1 "present when it is found on `PATH` or in its `bin_dir`".

2. **MEDIUM**: D4's new `probe` sentence ("a found program whose probe exits non-zero reads missing") together with D1's presence rule. Neither says which copy is probed when a program is both on `PATH` and in its `bin_dir`. For the `rustfmt` probe that choice decides the outcome.
   - The case: a toolchain installed earlier with the `minimal` profile, so `.cargo/bin/rustfmt` is a proxy without its component. Apt's `rustfmt` is in `/usr/bin` (also a universe candidate here, 1.93.1ubuntu1).
   - If the probe runs the copy found on `PATH`, it passes, `rustup component add rustfmt` never runs, and a gate run with `.cargo/bin` first still lacks rustfmt.
   - The rustfmt clause of D4's rust bullet ("so a toolchain installed earlier with a profile that lacks it gains it") does not hold in that case.
   - Evidence: D1's changed sentence and D4's probe sentence state no lookup order.

3. **MEDIUM**: the new install-flow acceptance row ("a failed download (the fake runner fails the command), the program marked failed…"). This row cannot catch the defect F1 named.
   - With a fake runner the command's exit status is whatever the fake returns, so the row passes just as well if D3 goes back to `sh -c`.
   - The defect is the shell the runner is handed: dash, with no pipefail, turns a failed download into exit 0. Nothing pins that the command is started as `bash -o pipefail -c`.
   - This break happened before, since the walkthrough lens observed it on this machine.
   - Evidence: D3 "runs it … through `bash -o pipefail -c`"; D7, under which tests start no real process; the acceptance row as quoted.

F3: no finding.

I created no throwaway repositories.

Tool calls:
- `apt-cache policy rustup rustfmt`: to see whether apt offers `rustup` and `rustfmt`, which my context did not show.
