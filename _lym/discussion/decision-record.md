## Goal

```markdown
Imported from [issue #405](https://github.com/Knatte18/loomyard/issues/405).

## Seen

A .NET hub landed two one-file changes: a help string built from existing defaults, and a test helper that lists source files through git.
Each Finalize gate ran tier0 and the slow tier1 whole, about 12.5 minutes, of which tier0 whole took under two.
The default `finalize` key is `{tiers: [0, 1], scope: all}`, and nothing in the gate config narrows it by what the change touches:
`risk.low_paths` narrows only keys of scope `diff`, and the dotnet scoper's impact closure is used only by computed, `--base` and `--card` scopes.
A hub that wants a short landing for a small change must narrow Finalize for every change, large ones included.

## Expected

The landing gate scales with the change.
A change whose impact closure is small, or whose paths a hub marks low risk, runs only the tiers and test classes the closure reaches at Finalize,
while a change that touches project files, shared types or high-risk paths still runs every landing tier whole.
A slow tier runs at landing only when the closure reaches one of its test classes.

## Workaround

Narrow the `finalize` key by hand for every run, or accept the full landing gate for every change.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F1 (class design, severity BLOCKING, open in rounds 2)
  - F2 (class decision, severity MEDIUM, open in rounds 2)
  - F3 (class consistency, severity BLOCKING, open in rounds 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-a69d77 -->
- Ruled by arbiter on 2026-12-08, on finding F2, at round 1 at Code-Bouncer of run finalize-gate-scales-with-change: Option (a). In narrowTiersByDir (internal/gatecli/scope.go), keep a directory group's tiers whole, and print the reason through assignShare's fallback line, when the dotnet diff_only or low-risk narrowing derives a share whose selected classes span more than one test project (len(derived.share.modules) > 1). Such a change counts as a shared-type change. The python and typescript scopers get no extra cut: their import closure follows every import of the changed module, so it has no gap from type names that are never spelled out. The computed, --base and --card forms and Finalize's --diff call keep their current rule. State the rule in the narrowTiersByDir doc comment, in the diff_only line of internal/gateslot/template.yaml, in the dotnet paragraph of internal/gatecli/doc.go and in the first Design decisions bullet of _lym/landing/summary.md. Add one assertion to the dotnet step of TestGateTest_ScopeFlows: an edit whose closure selects classes in two test projects runs the diff_only tier whole on a --gate finalize call.
<!-- /lym:ruling arbiter-r1-a69d77 -->

<!-- lym:ruling arbiter-r1-6043ca -->
- Ruled by arbiter on 2026-12-08, on finding F6, at round 1 at Code-Bouncer of run finalize-gate-scales-with-change: Accept the gap as the summary's fifth Design decisions bullet states it. A narrowed .NET tier whose filter excludes every selected class still builds. Its filtered vstest run discovers no test and passes (internal/gatecli/countersdoc.go:62-65), so the landing pays one build and never fails for this reason.
  Follow-up work outside the run, filed as the board note finalize-gate-sc-followup-6043ca (Skip a narrowed .NET tier whose filter selects none of the closure's classes).
<!-- /lym:ruling arbiter-r1-6043ca -->

<!-- lym:ruling arbiter-r2-9faff1 -->
- Ruled by arbiter on 2026-12-08, on finding F2, at round 2 at Code-Bouncer of run finalize-gate-scales-with-change: Accept the gap, option (a). Ruling arbiter-r1-6043ca already covers it. A narrowed .NET diff_only tier whose filter excludes every selected class still builds, then discovers no test and passes. The fifth Design decisions bullet of the landing summary states this. Building a filter preselection is outside the board entry's goal, and it is already filed as the board note finalize-gate-sc-followup-6043ca.
<!-- /lym:ruling arbiter-r2-9faff1 -->
