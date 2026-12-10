```yaml
lens: leanness
outcome: reported
```

Task: a leanness-lens review of the decision record and the support log, looking for content to move or cut.

**Findings**

- **MEDIUM — Constraints, "Leave-out causes have no named type".**
  This is a plan-level location fact: which function in which file sets the causes.
  The fence leaves that class of fact to Plan, and `relevant.md` already lists `memberMayLand` and `memberStands` in `internal/landingshed/finalize_batch.go`.
  No decision rests on the causes lacking a type.
  Fix: cut the bullet; `relevant.md` holds the pointer.

- **MEDIUM — D1, "alone" against "in the same calls".**
  D1 bounds the longest tier1 test at 6 s "alone", but reads that time from the `--- PASS` lines of the whole-package calls.
  In those calls the test runs beside the package's other tests, not alone.
  The bound and its measure disagree, and the D1 acceptance bullet carries the same mismatch.
  Fix: say the 6 s is read from the package calls D1 already makes, or name a separate `-run` call for the test.

- **LOW — Constraints, the bullets restating PATTERN entries.**
  The bullets for PATTERN-test-speed, test-stand-ins, test-isolation and leaf-packages, plus the `internal/loomcore` doc, restate rules every plan prompt carries.
  D3 and D7 already cite the two that matter to them.
  Completeness check: D3 needs the stand-in rule and the `internal/loomcore` import limit, and both are stated in D3.
  Fix: cut the five restating bullets; keep the research-preamble pointer only if D10 doesn't already carry it, and it does.

- **LOW — Constraints, the "Baseline" bullet.**
  Its per-test seconds from a call under load (66.6 s, 30.5 to 53.9 s, 38.0 s) are deliberation evidence for D1's bound and D5's split.
  The plan writer needs only the "before" figures for D1's comparison: the study's 31.5 and 32.6 s tier1 and 46.5 s tier2, plus the note that the loaded call is not comparable.
  Fix: move the per-test breakdown to the support log, Turn 3 already holds it, and keep the one-line before-figures.

- **LOW — D4's accepted-loss paragraph and the third Open risks bullet.**
  Both state the same lost real-git proof of the leave-out causes and bisection stops.
  Fix: keep it in D4; cut the risk bullet, or cut it down to the one new point, that a wiring regression shows only at landing.

- **LOW — Open risks, the `ts-cmdlym-one-parse` bullet.**
  It is a text-only overlap on a shared bookkeeping line, the study preamble and index.
  The board-scope lens treats that as no finding, and a rebase handles it.
  Fix: cut it; D10 already says "over what it lands" in substance.

- **LOW — Auto-mode assumptions.**
  It repeats D1's 12, 25 and 6 s figures.
  Fix: say the "with room" targets are self-picked, citing D1, without restating the numbers.

- **LOW — D7's last sentence.**
  "Test support stays in `internal/loomcli`'s `_test.go` files" restates PATTERN-test-isolation's default, so it can be cut.

No further tool calls were made.
