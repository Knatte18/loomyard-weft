```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: for each change in the diff, find what reads or asserts it and check whether the diff leaves any of it wrong.

**Per change, the set found:**

1. **PATTERN.md entry rewrites (40 entries).** The wording of every changed line, in rule text, size and `(test)` and link tails, is covered.
   - **Size and cap checks:** `internal/pattern/check.go`, with `MaxOverviewBytes`, `HeadroomBytes` and `MaxEntryTextChars`=280. Covered. The overview is 13,334 bytes and the longest rule text is 217 characters (`PATTERN-lym-files`).
   - **Headroom lint:** `internal/patternlint/lint.go` and `internal/pattern/headroom.go`. Covered, because the overview shrinks.
   - **Go code or tests quoting the old wording:** grepping for removed clauses found none outside `pattern/` and `docs/research`. Covered.
   - **`docs/research/codex/.../data/prompt.md` and `step-1-explore-fan.md`:** these quote the old entry lines, but they are captured measurement records, so not a finding.
   - **Background files under `pattern/`:** several open with the old overview wording, for example `PATTERN-hub-view.md:7`, `PATTERN-config-layers.md:3`, `PATTERN-gate-farm.md:8`, `PATTERN-network-module.md:8` and `PATTERN-cli-cobra.md:3`. No check makes a background match the overview: `internal/pattern/check.go` and `internal/pattern/doc.go` hold no such rule. The change description says this openly. Covered.
   - **Heddle store:** it only holds local entries (`PATTERN.local.md`), per `internal/landingshed/deps.go:364` and `internal/heddleengine/target.go:105`. The shortened `PATTERN.md` lines leave no copy stale. Covered.
   - **Rendered directives:** these read `PATTERN.md` at call time, and this round's own instruction-1 shows the new text. Covered.

2. **`contracts/specs/loom-discussion-spec.md:49-50`, the new "list the entries you shorten" rule.**
   - **`pattern-line-unprescribed`** (`internal/loomshed/patternplan.go`): each new `changes` bullet needs a card that fences its line, so a declared shortening is carried out and checked. Covered.
   - **`patternHeadroomWayForward`** (`patternplan.go:25`) and `contracts/specs/loom-plan-checks-spec.md:241-253`: still route late shortening through `lym loom decision add ... --pattern-action changes`. They agree.
   - **`contracts/stencils/loom/loom-block-plan-format.md:34-35`:** has the shortening go on the growing card or before it. Consistent.
   - **`patternlint.WayForward`** (`lint.go:21`): consistent.
   - **Headroom bound:** see finding F1.

3. **`contracts/stencils/pattern/pattern-directive-designer.md:21`.**
   - **Stencil wording, judged against the board entry's Idea ("states which entries it shortens, when the entry would pass the line"):** carried. No other designer rule is dropped or weakened.
   - **Sibling directives** (implementer, review-fix, orchestrator): they need no matching rule, because only the designer writes `## PATTERN changes`. Covered.
   - **`PATTERN.local.md`:** the rule names `PATTERN.md` only. A local entry adds no bytes to `PATTERN.md`, so for that case the rule is correctly silent. Covered.

4. **Commit messages, departures and declared PATTERN changes.**
   - No `Pattern-Departure:` or `Loosened-Check:` trailers, and none is needed.
   - The record declares no PATTERN changes, so there is nothing to land.
   - The commit's byte figures match measurement: base 15,636, head 13,334, and 15,564 − 13,334 = 2,230.

**Findings:**

- **F1. LOW, consistency.**
  - **Location:** `contracts/specs/loom-discussion-spec.md:49` and `contracts/stencils/pattern/pattern-directive-designer.md:21`.
  - **Summary:** The new trigger, "would take `PATTERN.md` past its headroom line", does not match the bound the lint enforces. The limit is `max(len(base), HeadroomBytes, merged)`, so when the overview already stands above the line, any growth fails, even though nothing is newly "taken past" the line. The base of this very task was in that state: 15,636 against 15,564. A designer in that situation reads the rule as not applying, then fails `pattern-headroom` at plan time, which is the stop the rule exists to prevent.
  - **Evidence:** `internal/pattern/headroom.go:11-12` (`HeadroomLimit`) and `internal/patternlint/doc.go` ("An overview that stays above the line, or shrinks, passes", meaning only growth above the line is a finding).
  - **Fix:** word the trigger as "would grow `PATTERN.md` past its headroom line, or grow it at all while it stands above the line".

No throwaway repositories created.

**Tool calls:**
1. Grep of the repository for removed entry clauses, plus `internal/pattern/check.go` for an overview-to-background check. The context had not searched consumers of the removed wording.
2. Read of `loom-discussion-spec.md` lines 25-60 and a grep of `contracts/` for "headroom". The context held only the diff hunk, not the spec section or the other headroom contracts.
3. Grep of `landingshed`/`heddleengine` for PATTERN store writes and of `pattern/doc.go` and the directive stencils for background-opening rules. This checks whether a mirrored copy of the entries goes stale; the context lacked it.
