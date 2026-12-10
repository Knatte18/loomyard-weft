---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/heddlecli/verbs.go:233
    summary: In the set verb's Long help, the --layer lym description starts one column left of every other flag's description
    fix: "In internal/heddlecli/verbs.go, in the set command's Long text, change the line `  --layer lym           override the text of the shipped entry with the given` to `  --layer lym            override the text of the shipped entry with the given`, adding one space so the description starts in the same column as `--when-tracks <glob>   render` and the other flags. Leave the two continuation lines below it as they are."
---

### [LOW] Misaligned --layer lym line in the set help

**Location:** `internal/heddlecli/verbs.go:233`

**Issue:** When the diff removed the `--layer operator` lines from the `set` command's flag block, it also dropped one space from the `--layer lym` line.
That line now has 11 spaces where the base had 12.
Every other flag's description starts at column 23, which is where `--layer lym`'s own continuation lines still align, but its first line starts at column 22.
I confirmed this with `cat -A` on lines 218–246.

## Rejected

- The `fix:` prefix on 21c738790's subject (lens:code-affected-set, NIT). It differs from the repository's unprefixed imperative subjects, but rewording a commit means rewriting history, which this run's rules forbid (`git commit --amend` is refused). The subject still describes its diff accurately, so there is nothing to fix.
- Expected passage text in the render tests taken from `shippedStore` (handler, considered). `shippedOrchRulesText` reads the entry from the shipped data, the same way the tests already take `glossaryCoreText`. The assertion is about which passages an orch session gets and in what order, not what they say, so this is not a tautology.

## Focus notes

Every focus entry was driven. Verdicts:

- **Orch rules: shipped or dropped.** Six of the goal's rules ship in `lym-orch-rules`. Each dropped rule is already in lym's shipped text:
  - "Write every file in English" is in `contracts/orchrole/orch-role.md:314`.
  - The "test" part of "never run a test, trial or python yourself" is in `orch-role.md:301`, which says to run no test suite yourself. The rest ships as "Never run a trial or a Python program yourself".
  - "A task body works without hub config" is in `board-policy.md:16`.
  - "A trivial change takes `speed`" is in `board-policy.md:49`.
  - "The orch note holds only current state; lasting rules go in heddle" is in `orch-role.md:349-350` and `orch-role.md:355`.

  Not a defect.
- **Wording and order.** "Name an entry by its handle, slug and what it does" adds only "its" to the operator's wording. The `lym-quotes` line is the operator's wording verbatim. Each rule is one short line.
  - Order 50 puts `lym-quotes` after `lym-notebooks` (40) among the agents-file entries.
  - Order 200 puts `lym-orch-rules` before `lym-glossary` (`glossaryOrder` 300), so the comment on `glossaryOrder` still holds.

  Not a defect.
- **Placement rules, PATTERN, change.** Section 2 of `placement-rules.md` now names the `orch-prompt` target as an orch carrier, with the orch role as the other carrier for a shipped rule. The background's carrier bullet in `PATTERN-heddle-instructions.md` already lists both. The board entry asks for `orch-prompt` explicitly, and the shipped glossary already uses it.

  The `Pattern-Departure` trailer covers only the Haiku bound, which the record's added entry rules on. Editing the placement rules needs no departure, because the PATTERN entry defers to that file. They agree.
- **Operator-layer leftovers.** A repo-wide grep finds no leftover symbols, flag, help text, grant or wording. `standalonestate.AbsoluteUserConfigDir` keeps its other production callers. `--layer operator` is now refused as an unknown layer before any write, and list, get, set and remove otherwise behave as before. The only leftover is F1.
- **Tests.**
  - The render subtest that was deleted tested only the operator layer.
  - The CLI subtest was rewritten onto a repository entry and still checks the condition its new name states. No other heddlecli subtest covers `--when-tracks` end to end, so it duplicates nothing.
  - The new `store_test` rows are required, because that test pins the count and order of shipped entries.
  - Fix commit 21c738790 updates the orch passage expectations in place and adds no new test.
- **Commit messages.** Each body describes its diff accurately. The `fix:` prefix is rejected above.
