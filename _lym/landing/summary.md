# Summarize long target lists in gate stderr lines and slot labels

Issue #394 reported a second symptom besides the missed tier1 run: reading a long target list is expensive.
`lym gate test` over a wide scope printed every target in several stderr lines and in its slot labels.
An agent reading the call's output, or a waiter listing that shows the label, read each target.

`internal/gatecli/targetlist.go` adds `renderTargetList`, which every such line now uses.
It joins up to eight targets (`targetListWholeLimit`) whole, with the separator each line used before.
A longer list shows its count and, for each directory one level below the list's common directory, how many targets it holds,
for example `47 targets (6 under ./cmd, 41 under ./internal)`.
When those directories also exceed the limit, it shows `47 targets under ./internal`.
When the targets share no directory, it shows the count alone.

Lines that now use it:

- the line saying no package of an invocation's targets holds a test of the tier, on this machine (`narrowedSteps`) and on the farm;
- the slot holder and wait label `tierSite`;
- the line naming the packages whose edited test files add tier1 to a `--card` call;
- the budget re-run line and the cause line of a failed budget re-run;
- the refusal of explicit targets that no tier's command takes;
- the marked-scope refusal and the narrowed-scope line in `only.go`.

## Design decisions

- **Logs and records keep every target.**
  The budget re-run line goes to stderr summarized and to the run log whole.
  Run records and the commands they hold are unchanged.
- **`gateslot.BudgetLine` stays whole.**
  Code reads the package list back out of that line, so shortening it would break those readers.
- **Refusal wording.**
  The refusal for targets no tier takes now reads `so its targets, ./a ./b, reach no tier this call runs`,
  so it still reads correctly when the list is summarized.
  Its test expectation in `tiers_test.go` changed to match.
- **Grouping.**
  Targets are grouped one directory below their common directory, so the summary works for `./internal/x`, `./internal/...` and full import paths alike.
- **Out of scope.**
  The cost of an implementer reading a plan card whose own target list is long is not addressed here.
  It concerns the plan card's reading rule, not gate output, and is filed separately.

## Merge danger

**Door:** two-way
**Blast radius:** gate
