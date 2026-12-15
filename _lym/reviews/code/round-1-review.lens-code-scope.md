```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff to the decisions that ask for it (lens code-scope).

The answer key is the decision record alone. It has no `Added after Discussion` entries and no rulings. Its Goal has two points:
- **G1**: judge a merged tree against the hard cap when the growth comes from a parent merge. The goal allows rebasing the base in Parent-Align's fixer instead.
- **G2**: make `lym gate test` run the verify gate's base comparison, so the disagreement surfaces earlier.

**Changes to decisions**

| Change | Traces to |
|---|---|
| `patternlint` finds the latest parent merge (`Base`, `BaseAt`, `mergedBytes`, `latestParentMerge`); `pattern.HeadroomLimit` and the `mergedBytes` argument of `Headroom` | G1 |
| Bytes the branch was over its limit before the merge are taken off | G1, which excuses only growth that comes from the merge |
| Gate `pattern` step lints from `branchLintBase`; `commentLintBase` renamed; stderr line for an unreadable base | G2 |
| Pattern finding names `lint-pattern --base <base>`; `gatefix-body-card.md` passes `--base` | Forced by G2: a re-check without the base would compare with HEAD |
| `Lint` and `lint-pattern --base` read the working tree instead of HEAD | Forced by G2: a card gate lints uncommitted edits. The verify gate refuses a dirty tree first (`verifygate.go`, `DirtyPaths` before the lint), so its verdict is unchanged |
| `pattern-headroom` uses the merged limit (`patternplan.go`, `plancontext.go`, `PatternBaseReader`) | Forced by G1: shared `Headroom` signature, and the plan gate would otherwise refuse after such a merge |
| `pattern-card-headroom` measures from the branch base, and only for a card that grows the overview | Forced by G2: it predicts the card gate's lint, whose base moved |
| `internal/pattern`, `patternlint`, `gatecli` and `gateslot` docs and comments, `template.yaml` comment, `docs/overview.md`, `loom-plan-checks-spec.md`, `PATTERN-gate-slot.md`, verb help | Forced by G1 and G2 |
| Tests in `pattern`, `loomcli`, `loomshed`, `gatecli` | Cover or adapt to G1 and G2 |

No change is untraced. No PATTERN change is declared, and `PATTERN.md` is untouched.

**Decisions to changes**
- **G1**: built by the first two rows. The fixer-rebase alternative is not built, and the goal's "or" does not need it.
- **G2**: built for gate keys that list the `pattern` lint. See F1 for the calls it does not reach.

**Findings**

**F1. LOW, class `scope`, `internal/gatecli/run.go` (the `request.gate != ""` condition before `runKeyLints`)**
- **Summary:** G2 reaches only a `--gate` call whose key lists `pattern`. The calls in the reported halt look like plain or `--tier` runs, which run no lint, so they still give a green gate with no headroom check.
- **Evidence:**
  - `run.go` runs lints only when `request.gate` is set, and `internal/gatecli/doc.go` says "a call with manual flags runs none".
  - In `internal/gateslot/template.yaml:42` only the `card` key lists `pattern`; `darn-write`, `code-burler-fix` and `finalize` (lines 45, 48, 49) do not.
  - This hub's `_bolt/_lym/config/gate.yaml:68-69` gives `darn-write` and `code-burler-fix` `lints: [tiers]` only.
  - The only gate call my search found in `contracts/stencils/landing/landing-template-fixer.md` is line 53, a `--tier` call.
- **Why only LOW:** G1 removes the false refusal that caused the halt, and the verify gate still lints from the merge base itself. What stays late is a finding for the branch's own growth.
- **Fix:** state in the change description that the new base applies only to gate keys that list the `pattern` lint. Adding the lint to more keys is a config choice the goal does not spell out.

**Tool calls**
1. One grep over the hub's `gate.yaml`, the gate template, and the landing and darn stencils. My context lacked which gate keys list the `pattern` lint and which gate calls the merge fixer is told to run. The worktree's own `_lym/config/gate.yaml` does not exist.

I created no throwaway repositories.
