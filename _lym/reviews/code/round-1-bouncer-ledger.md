---
round: 1
ledger:
    - key: rustfmt-unasked-child-module-rewrites
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: rustfmt-single-root-edition
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: gate-template-misses-nextest-and-rust
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: rust-doc-omits-doctests-never-run
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: farm-bar-cause-old-results-file-meaning
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 opened five findings.

- The format step runs rustfmt, which also rewrites the out-of-line child modules of a changed file.
  The step neither commits nor restores those, so the worktree is left dirty.
  The review reasoned this from rustfmt's documented behaviour and did not run it.
- The format step takes one edition from the root `Cargo.toml`, which is wrong for virtual workspaces and for members with their own edition.
- `internal/gateslot/template.yaml` still lists the old counters, results rules and scoper rows.
- `docs/rust-hub.md` does not say that no tier runs doctests.
- The farm bar's printed cause and two `internal/farmcore/placement.go` comments keep the old meaning of `ResultsFileStaysLocal`.
