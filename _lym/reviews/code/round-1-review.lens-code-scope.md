```yaml
lens: code-scope
outcome: reported
```

The decisions are each goal point of the board entry under `## Goal`. The record has no `Added after Discussion` entries.

**Per change, the decision it traces to**

- **C1** sets the four variables in `HermeticGitEnv`'s `Once` block (`internal/gitkit/hermetic.go:68-87`). It traces to G1, G2, G3 and G4, and it builds G1 with a different value than the entry names.
- **C2** rewrites the header and doc comment of `internal/gitkit/hermetic.go` (lines 1-3 and 20-21). It is forced by C1.
- **C3** adds two lines to the layer B paragraph in `internal/gitkit/doc.go` (lines 37-38). It is forced by C1.
- **C4** adds `TestHermeticGitEnv_RefusesHostedOriginsAndPrompts` in `internal/gitkit/gitkit_test.go`. It is forced by C1, as C1's test.
- **C5** drops the three `t.Setenv` lines from `TestPRReviewGateFailureMail` and changes its doc line (`internal/loomcli/prreview_mail_integration_test.go:60-63`). It is forced by C1. It also traces to the entry's "The one test that hit it now sets the variables itself, which protects no other test."
- **C6** adds a bullet to `pattern/PATTERN-test-isolation.md` (lines 10-11). It is forced by C1, as the rule document.

**Per decision, the changes that build it**

- **G1** is `GIT_ALLOW_PROTOCOL=file` for every test. C1 builds it as `file:ext:http`, so the value departs from the entry (see F1).
- **G2** is `GIT_TERMINAL_PROMPT=0`. C1 builds it.
- **G3** is `GIT_ASKPASS` set to empty. C1 builds it.
- **G4** asks to check whether `SSH_ASKPASS` needs the same treatment. C1 builds it by clearing `SSH_ASKPASS`, and C1's comment and `_lym/landing/summary.md` "Design decisions" state the reason.
- **G5** asks to check whether any test relies on a non-file protocol. It was checked, and the result is reported in summary.md and the C1 comment: tests rely on ext and on http to loopback. No change is owed beyond C1's value.

No change goes beyond what the decisions ask for.

**Findings**

- **F1** — MEDIUM, class `decision`, at `internal/gitkit/hermetic.go:78`.
  - Summary: `GIT_ALLOW_PROTOCOL` is set to `file:ext:http`, but the board entry asks for `file`.
  - Evidence: the decision record's Goal, `_lym/discussion/decision-record.md:23`, reads "`GIT_ALLOW_PROTOCOL=file`". The record has no `Added after Discussion` entry, and no commit in the range carries a `Pattern-Departure:` trailer (`git log` output: a649d9ab8, 0981c1079, 14ebeecd3). The widening is justified only in summary.md's "Design decisions" and the commit body of a649d9ab8.
  - Why it matters: G5's check gives the widening a reason, but the entry states the value outright and the widening has a cost. An `http://` origin on a non-loopback host is still reached, against the entry's "must neither reach the network".
  - Fix: leave the code as it is and defer to the run's parent. The sound change is the parent ruling either to accept `file:ext:http` or to require `file`, which means reworking the ext and loopback-http tests. That ruling is outside the fixer's write surface.

Tool calls: none.
