---
round: 1
entries:
  - key: formatter-testdata-skip-go-only
    status: closed
    finding: F1
    reason: "1923f7443: Format (internal/sourceformat/format.go:112) skips underTestdata files for every formatter kind; comments in format.go and doc.go, docs/languages.md:78 and a format_test.go row with a .rs fixture agree"
  - key: harness-gap-study-outcome-stale
    status: closed
    finding: F2
    reason: "fc850a02f: the preamble outcome of docs/research/harness-gap-survey.md and its Outcome line in docs/research/README.md record Rust plan glyphs and the Rust --card scope; status stays open, the line still opens with open; and the body is unchanged"
---
