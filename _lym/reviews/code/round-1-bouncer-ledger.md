---
round: 1
ledger:
    - key: formatter-testdata-skip-go-only
      rounds:
        - 1
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
    - key: harness-gap-study-outcome-stale
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: change-description-omits-formatter-decision
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: rust-nested-block-comment-attribute-scan
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: rust-rename-hits-visibility-path
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
---
Round 1 (first round, no prior ledger) filed five findings, all still open.

- `formatter-testdata-skip-go-only` (F1): the parent's added decision that every formatter kind skips `testdata` is unbuilt in `internal/sourceformat`.
- `harness-gap-study-outcome-stale` (F2): `docs/research/harness-gap-survey.md` and its `docs/research/README.md` entry do not report the Rust plan glyphs.
- `change-description-omits-formatter-decision` (F3): `_lym/landing/summary.md` follows from F1.
- `rust-nested-block-comment-attribute-scan` (F4): the attribute scan in `internal/planglyph/rust_attributes.go` does not count nested block comments.
- `rust-rename-hits-visibility-path` (F5): the rename in `internal/planglyph/handle.go` can swap a segment of `pub(in path)` instead of the declared name.

Each fix is a local correction that the finding text already states, so all are `mechanical`.
The two BLOCKING entries keep the loop open.
