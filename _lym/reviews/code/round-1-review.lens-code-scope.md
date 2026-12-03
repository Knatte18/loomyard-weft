```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. It traces the diff's changes to the amended board entry's goal points.

**Per change**

- **C1: the `AccountOverview` filter** (`internal/shuttleengine/claudeengine/accountverbs.go:286-292`). When `letters.listed` is set, it skips each registered account that no hub letter maps to. It traces to G2 and keeps G3: with an empty list, nothing is skipped.
- **C2: the `ShowAccounts` letter-map line and the marker for an account no hub letter maps to** (`accountverbs.go:201-209`). The `hubLettersText` line is now always printed. A letterless account gets "no letter of the hub maps to it, so no session of the hub runs on it" in place of its admission. It traces to G1.
- **C3: the tests** (`accountverbs_test.go`): a new overview row, the letter-map line added to the existing show cases, and a new show subtest. These are forced by C1 and C2.
- **C4: the docs.** The changes touch:
  - `accountkeeper.go` interface and type docs
  - `claudeengine/doc.go`
  - `accountverbs.go` doc comments
  - `hubgeom/doc.go` and `hubgeom/beammodes.go`
  - `boardengine/doc.go` and `boardengine/beammodes.go`
  - `beamcli/doc.go`
  - `battencli/overviewaccounts.go`
  - the `claudecli/cli.go` help text
  - `docs/reference/claude-accounts.md`

  These are forced by C1 and C2.
- **C5: the beam window's and `lym beam status`'s account blocks now drop unlinked accounts too.** This is a side effect of putting C1 in the shared overview rather than in the README's mapping. No goal point names these views. Only G2 is close, and it names the board README alone. The change description's design decision claims the change on purpose.

**Per decision** (goal points under `## Goal`; the record has no `Added after Discussion` entries)

- **G1:** `lym claude account show` lists every account registered with lym, by number, and makes plain which ones the hub's letters map to, so an unlinked account does not read as the hub's. It is built by C2, with C3 and C4.
- **G2:** with a non-empty `claude.account_letters`, the board README's account table lists only the accounts the hub's letters map to on this machine. It is built by C1 (through `hubgeom.readAccounts` into `boardengine.accountRows`), with C3 and C4.
- **G3:** with an empty `account_letters`, listing every registered account can stay. C1 builds it by keeping that behaviour: the `letters.listed != nil` guard.
- **The operator decision (2026-12-03):** account numbers are the machine's, and letters are the hub's mapping onto them. It is built by C2's letter-map line and the `[2]`-alone label.

**Findings**

1. **LOW · scope**, `internal/shuttleengine/claudeengine/accountverbs.go:288`
   - Summary: the filter also narrows the beam window's and `lym beam status`'s account blocks. The entry asks this only of the board README, which it calls "the hub's own view".
   - Evidence: the decision record's `## Expected`, second bullet, names only the board README. `beamcli/cli.go:424-429` and `battencli/overview.go:730` both read the same `hubgeom.ReadAccountOverview`. The summary's "Design decisions" first bullet claims the wider effect.
   - Fix: either keep it and let the parent rule that the beam views count as hub views under G2, or move the filter to `hubgeom.readAccounts`, which feeds only the README.
   - Severity is LOW because the beam views are read through the same hub's config, the change description declares the effect, and it contradicts no goal point.

No other change lacks a trace, and every goal point is built.

Tool calls: none.
