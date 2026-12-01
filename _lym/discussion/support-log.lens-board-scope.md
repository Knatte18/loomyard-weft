```yaml
lens: board-scope
outcome: reported
```

Lens: board-scope. I checked the record's fit with the board entry, the touching entries, the peers and parent commits, and decision notes.

**Findings**

1. **MEDIUM (scope): D4 and D5 place the git output parsers outside the core, against the entry's idea point.**
   - Evidence: the entry's Idea says to "move the rules listed above into `internal/fabriccore` as table rows", and its list includes "the git output parsers".
   - D5 moves only four of the five into the core. D4 sends the parsers to `internal/gitrepo` instead, and counts their lines against fabric.
   - D5's rationale gives a reason, but the record never says it departs from the entry's wording. Parsing a string is pure, so fabriccore could hold it.
   - The record should state the departure and its reason as part of D4 or D5, or put the parsers in the core.

2. **MEDIUM (scope): D1 leaves the per-verb git process targets to be measured at run time.**
   - Evidence: the entry says "Size the result before any run, in engine lines, git processes per verb and engine test time, so the task states reachable targets for each."
   - D1's git-process row has "measured at the merge base" as its before value. Each verb's target is relative to that unmeasured baseline, so only pull's fast-forward case has an absolute number (8).
   - The engine `tier1` time also has its before figure "measured again at the merge base", though 155.3 s anchors it.
   - The record should state at least estimated per-verb counts from today's code, as the first explorer gave them (for example add 15-30, remove 20-40), with an absolute target for each verb. Otherwise it should name why those counts cannot be had before the run.

3. **LOW (consistency): D9 and the Scope's out-of-scope line can be read as freezing signatures that `fabric-branch-and-handle` will change.**
   - Evidence: `fabric-branch-and-handle` (T25) depends on this task. Its Idea changes the signatures of `fabricengine` reads to pass one repository handle per listing: `taskBranchOnOrigin`, `childOnOrigin`, `parkedOnOrigin`, `codeTip`, `originParentHolds` and `localParentHolds`.
   - The record leaves that work to T25 and says D9 keeps those reads' exported signatures. That is not a conflict, since T25 runs after this task, and the Open risks line names the ordering.
   - No change is needed, but D9 should not be read as a rule that blocks T25.

**Goal points of the entry**
- Read each verb's snapshot once (`dotgit`, in-process refs, one fetch): met by D2.
- One shared runner per action kind, so the action list is the only git sequence: met by D3.
- Move the five listed rules into fabriccore as table rows: partly met. Four of them are covered by D5, and the parsers go elsewhere (finding 1).
- Cut the engine tests to broad tests and lower the builder call cap: met by D7.
- Rewrite PATTERN-fabric-core's Tests rule to the engine-test decision: met by D10, with the PATTERN changes bullet and the background's Tests section.
- Size the result before any run in engine lines, git processes per verb and engine test time: lines are met in D1, test time is mostly met, and git processes per verb are partly deferred (finding 2).
- The title's goal, fabric below its pre-restructure size of 40,442: met by D1's target of below 40,000.
- Operator decision that the run time and tests come down and git behaviour may change: met by D1, D7 and D8.
- Operator decision on engine tests (broad tests over real repositories, one per action kind and flow shape; narrow tests dropped): met by D7. D7 keeps one gate test and one test per lock, and records that as an auto-pick.

**Entries, peers and commits checked**
- `fabric-branch-and-handle` (T25, depends on this task): no conflict (finding 3).
- The `fabric-core` project (P4): it groups only landed entries, so no conflict.
- Peers from `lym loom peers`:
  - `farm-caches-modules`, `darn-asks-parent-deferred-428132`, `plan-review-loop`, `webster-batch-recovery`, `drift-halt-fixes` and `risk-tier-by-paths`: none touch fabric, so no conflict.
  - `project-chain-settings` touches `internal/pairteardown/teardown.go` only as a caller of fabric. D9 keeps the API, so no conflict.
- Parent commits: `lym loom peers` lists none.

**Decision notes**
- No `Decision for fabric-engine-redesign:` note is on the board, so there was nothing to read and nothing I could not reach.

**Tool calls**
- None. My context already held `lym board list`, `lym board get` for this task and for `fabric-branch-and-handle`, and `lym loom peers`.
