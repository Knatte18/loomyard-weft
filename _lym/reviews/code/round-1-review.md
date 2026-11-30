---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: The change description and the new comments call the revision the task's fork point and say its diff holds every parent commit since the fork, but after an earlier merge-in it is the parent tip last merged, so the diff holds only the parent commits since that merge
    fix: "Reword every place the diff names the revision so it says what `before.taskBase` is: the task's merge base with the parent read before the merge-in, which is the parent tip last merged into the task, or the fork point when no merge came before. Places: `_lym/landing/summary.md` (the `What changes` bullet 'The revision it names is the task's fork point before that merge' and 'The diff from there holds the run's own change and every parent commit since the fork', and the `Design decisions` fork-point bullet, which names only the retry case and not an earlier Parent-Align merge); `internal/landingshed/finalize.go` `mergeInBase` field comment and the `gateAndFix` doc lines 'Tier0 then runs over the diff from the task's fork point before that merge' and 'the parent's commits since the fork'; the `gateAndFix` Info log text 'the diff from the task's fork point'; `internal/landingshed/doc.go` lines 88-90; `internal/gatecli/doc.go` line 116; `pattern/PATTERN-gate-slot.md` lines 128-129; and the `internal/gateslot/template.yaml` comment 'the diff from the task's fork point'. Use wording such as 'the diff from the task's merge base with the parent before that merge, which holds the run's whole change and the parent commits merged by it'. In the summary, also say that parent commits an earlier merge-in already brought are left to the gate that merge-in ran. Change no code."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gatecli/scopes_integration_test.go:250
    summary: No test reaches the fallback branches tier0BaseScope and computeScope add for --tier0-base (inert-only diff, derivation fallback to whole, no kept tier0, scoper other than go, allScope's empty scope taking precedence)
    fix: "In the `--tier0-base runs tier0 ...` subtest of `TestGateTest_Scopes`, add cases on fresh `newScopesHub` fixtures, either as a table inside the subtest or as more subtests beside it. (a) Keep tier1's `covers` (do not delete it) and assert that every tier runs whole over `./...` with no derivation line. (b) Under `scopesConfigWith(t, \"none\", ...)`, assert every tier runs whole. (c) Set `gate.inert_paths` to match only the file changed since the fork-point commit, and assert that tier0 makes no invocation, that stderr carries the 'every changed file is inert, so the scope is empty' line naming tier0, and that tier1 runs `./...`. (d) Pass a revision that is not an ancestor of HEAD and assert the 'the scope falls back to whole' line with every tier whole. Unverified: whether `newScopesHub` can make a non-ancestor commit and set `inert_paths`. If it cannot, cover (d) by a base whose `go list` fails, or drop (d) and name it in the commit message. Each assertion must fail when its branch in `tier0BaseScope` is removed; that is unverified until the fixer runs the test against the broken code."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/scope.go:196
    summary: A darn Finalize's tree-scoped call, the key's call followed by targets, gets --tier0-base appended. The explicit-targets branch then ignores the flag without a notice, while Finalize logs that tier0 ran over the diff from the fork point.
    fix: "In `computeScope`'s `case len(request.targets) > 0:` branch, print a line on `request.stderr` when `request.tier0Base != \"\"`: 'gate test: explicit targets replace the scope of --gate <key>, so --tier0-base narrows nothing'. In `pattern/PATTERN-gate-slot.md`, after the new `--tier0-base` sentence, add that a darn Finalize's tree-scoped call keeps its targets, which the flag does not narrow. Do not refuse the combination: a refusal would fail every darn Finalize whose parent moved."
  - id: F4
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/gatecli/cli.go:95
    summary: The commit that fits the help text to its size cap deletes the unrelated help sentence on how a tier's summary line shows wait and wall time. No decision asks for that removal.
    fix: "Restore the line 'Each tier's stderr summary line shows its slot wait as wait and its run time without that wait as wall.' after 'The exit code is the first failing run's own, or 0.' in the `test` command's `Long` text. Win back the same length by shortening this task's own wording, for example by writing 'bar --diff or --tier0-base' tersely or by shortening the new flag's usage string if that counts toward the cap. Unverified: where the size cap is enforced and whether usage strings count toward it. The grep did not find the cap's definition in `internal/clihelp` or `internal/gatecli`."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The two-way door does not account for verified-tree record entries the new binary writes. An older binary's passedByAnotherCall counts a pass of the key's own call plus --tier0-base as another verify's pass, so a Finalize resumed on an older binary over such a tree can narrow with --diff."
    fix: "In `_lym/landing/summary.md`'s `## Merge danger` section, change the `**Door:**` line to `one-way`. Old code reads the verified-tree entries a narrowed landing leaves, its own key's call with `--tier0-base` added, as another call's pass: it excludes only the key's call and `DiffCall` of it."
  - id: F6
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/doc.go:126
    summary: The package doc's Scope section ties scope form base to --base. A --tier0-base run also labels every tier's run record base, its whole tier1 and tier2 runs included, and the doc does not say so.
    fix: "In `internal/gatecli/doc.go`, in the `--tier0-base` sentences added near line 114, add one sentence: 'Every tier of such a call records scope form `base`, the tiers that run whole included.'"
---

### [MEDIUM] The diff calls its revision the fork point; after an earlier merge-in it is the last merged parent tip

**Location:** `_lym/landing/summary.md`, and the comments, log text, pattern and template lines the fix lists

**Issue:** `mergeInBase` is `before.taskBase`, which `readMergeBefore` reads as `deps.MergeBase(parent)` (`internal/landingshed/parentalign.go:24,42`); its own field comment calls it "the parent tip last merged into the task".
When Parent-Align or an earlier Finalize pass has already merged parent tip P1, the revision is P1, not the fork.
The diff from P1 holds the run's whole change, since the task tree is P1 plus that change, but only the parent commits after P1.
The summary says the diff holds "every parent commit since the fork".
Its design bullet names only the retry case.
Elsewhere the repository keeps "fork point" for the original fork and names the other base separately (`internal/landingshed/deps.go:322`: "the fork point or the parent tip an earlier merge brought in").
The behaviour still meets the entry's aim.
A break between the run's change and an earlier parent commit shows in a package the run's change reaches through the import graph, which the narrowed set includes, and the earlier merge-in's own gate checked that pair.
The wording, though, states a stronger guarantee than the code gives, in the very text the operator reads to decide this trade.

### [MEDIUM] tier0BaseScope's fallback branches have no test

**Location:** `internal/gatecli/scopes_integration_test.go:250`

**Issue:** The one `--tier0-base` scope test deletes tier1's `covers` (line 254) so it reaches the narrowed branch alone.
`tier0BaseScope` (`internal/gatecli/scope.go:194-234`) and the new `computeScope` branch (`scope.go:174-178`) add these branches, and no test reaches any of them:
the whole run when no kept tier is tier0, the whole run under another scoper, the empty tier0 share over an inert-only diff, the whole fallback on `targets.Whole`, and the empty `allScope` result taking precedence.
In this hub's config tier1 does not cover tier0, but a hub where it does takes the untested branch on every narrowed landing.
The guard-scan and derive refusals reuse the computed path's helpers, so they are left out.

### [LOW] --tier0-base on a darn tree-scoped call narrows nothing, silently

**Location:** `internal/gatecli/scope.go:196`

**Issue:** `darnTreeScope` renders the key's call followed by the touched trees' targets.
`keyRunsWhole` reports true for a key of scope all whatever its targets, so `gateAndFix` adds `--tier0-base`.
In `lym gate test` the explicit-targets branch is taken before the `request.all` branch and ignores the flag.
The run is correct, since the targets run, but the Info line at `internal/landingshed/finalize.go:1326` and `pattern/PATTERN-gate-slot.md` describe a narrowing that did not happen.
The verified-tree record then holds a command whose flag did nothing.
The `--diff` form has the same shape, but this round leaves it alone: the diff does not change it.

### [LOW] An unrelated help sentence is dropped to fit the size cap

**Location:** `internal/gatecli/cli.go:95`

**Issue:** Commit `fef889a3a` removes "Each tier's stderr summary line shows its slot wait as wait and its run time without that wait as wall." from the operator help.
No decision asks for this, and no trailer explains it.
`TierSummaryLine`'s doc comment still states the contract, but the operator-facing help no longer does.

### [LOW] The merge danger door is two-way while old code misreads the new record entries

**Location:** `_lym/landing/summary.md`

**Issue:** The diff leaves verified-tree entries whose command is the key's own call with `--tier0-base <rev>` added.
The base's `passedByAnotherCall` (`command != own && command != gateslot.DiffCall(own)`) counts such an entry as another verify's pass.
After a revert, a Finalize that resumes with an up-to-date merge over such a tree would run `--diff`.
That trusts a tree whose tier0 ran narrowed.
The window is narrow, but it is a record another binary reads, which the rubric names as against a two-way call.

### [NIT] The scope-form doc does not say a --tier0-base call records form base

**Location:** `internal/gatecli/doc.go:126`

**Issue:** `tier0BaseScope` returns form `base`, and every planned run takes `sc.form`, so whole tier1 and tier2 runs are labelled `base` too.
The form is display-only (`report.go`, `TierSummaryLine`), and green records judge wholeness by the share, so nothing misreads it.
The package doc still ties the label to `--base` alone.

## Rejected

- Path selection across passes and restarts (focus 2): none found.
  A failed narrowed gate's fixer re-run uses `fz.gate`, the whole call.
  A flaky rerun repeats the narrowed command.
  A second merge-in in the same process re-reads `taskBase` as the tip merged on the first pass.
  A resumed process whose merge is up to date takes the `--diff`-or-whole branch, and the new prefix test keeps a narrowed pass from opening `--diff`.
  `failAsCulprit` and the merge under the lock set `mergeInBase` without gating, and the next `mergeParent` overwrites it.
- Records of a narrowed run (focus 4): none found.
  `ranWhole` and `recordPass` judge wholeness by the tier's share and by coverage, so a narrowed tier0 never records whole-green, and whole tier1 and tier2 runs do.
- The `passedByAnotherCall` prefix test (focus 5) excludes exactly the key's own call with any added flag or target, which is stricter than before and matches its doc comment.
- The mergeInBase value after a real earlier merge (focus 6) is the existing `readMergeBefore` read, which the merge record already uses, so the stubbed `MergeBase` row is enough.
- The summary states what the parent's added entry requires: tier0 runs whole at every adopt gate and at a Finalize with an unmoved parent and no other pass, and no scheduled whole tier0 run on main exists.
  The blast radius `landing` covers what the diff can break.
