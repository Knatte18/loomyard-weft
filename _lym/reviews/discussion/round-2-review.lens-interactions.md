```yaml
lens: interactions
outcome: reported
```

Task: interactions lens — check pairs of the record's decisions for one undoing or contradicting another, and check each acceptance criterion and constraint against the decisions it touches.

**Pairs checked**
- D1 × D3 (the exemption ceiling as the budget a touched package is judged by): held.
- D1 × D5 (an entry at or under the default is ignored; droppable means measured under the default): held.
- D1 × D6 (load refusals against the seeded list and its ceilings): held.
- D2 × D3 (D2's "a package that failed or was killed is not checked" against D3's re-run with a failing test, and D3's killed re-run): **broken**, F-A.
- D2 × D5 (a cached or unmeasured package never reported droppable): held.
- D3 × D4 (a mixed result through Webster's whole rerun, Weaver's rerun and the landing flaky rerun): **broken**, F-B.
- D3 × D4 (a killed re-run's single measurement becomes a budget-only halt): **broken**, F-C.
- D3 × D4 (the queue-batch chain gate's touched set, give up and land alone): held.
- D3 × D5 (droppable judged on the lower of two measurements; no re-run for an exempt package under its ceiling): held.
- D3 × D6 (the window between rebuild and seed fails touched packages, and D6's bound says so): held.
- D1 × D4 (the way forward never names the exemption key): held.
- D4 × D5 (the droppable notice is no failure and no verdict class): held.
- AC1 against D1–D4 (one run record per tier run, the re-run writing none): held.
- AC2 against D2/D3 ("failed package, no budget finding" against "re-run with a failing test, budget finding kept"): **broken**, same defect as F-A.
- AC4 against D4 ("its rerun pass leaves the budget finding standing" at the landing verify, Webster and Weaver): **broken**, no mechanism to test, F-B.
- Constraint `PATTERN-gate-slot` × D3 (the re-run under the tier run's slots or lease): held.
- Constraint `PATTERN-test-speed` × AC1 (margins far from the bounds): held.

**Findings**

F-B — BLOCKING, design, `_lym/discussion/decision-record.md:86-102`
- **Summary:** D4 adds only a *budget-only* flag to `verifytree.Result`, so a mixed result (budget finding plus test failure) sets no flag, and no field carries its budget findings. Callers therefore have nothing to "keep" when the rerun passes.
- **Webster and Weaver:** their whole rerun is a fresh gate call that re-measures under D3 outside D3, which D4's own rationale forbids. On a pass, `Verify` writes the verified-tree record for the tree and command before the caller sees the result, so a `lym loom resume` after the halt returns `StatusSkipped` and passes.
- **Landing flaky rerun:** it returns the second result, a pass.
- **Evidence:**
  - `internal/verifytree/verify.go:119-120` and `:499` (pass recorded) and `:388` (skip)
  - `internal/websterengine/verifygate.go:588-604` (rerun pass, then `pass()`)
  - `internal/weaverengine/verify.go:161-175`
  - `internal/landingshed/verifygate.go:386-418` (returns `second`)

F-A — MEDIUM, consistency, `_lym/discussion/decision-record.md:41` against `:65-68`
- **Summary:** D2 says "a package that failed or was killed is not checked", but D3 keeps a budget finding for a package whose re-run failed a test, and lets a killed re-run's first measurement fail the package.
- An implementer applying D2 to the re-run drops the budget finding. That reopens the flaky-pass bypass the round-1 F5 fixer reason names.
- AC2's rows "a failed package (no budget finding)" and "a re-run with a failing test (… budget finding)" are told apart only by the reader's inference that D2 means the first run.
- **Evidence:** `decision-record.md:41`, `:65-68`, `:156`.

F-C — MEDIUM, design, `_lym/discussion/decision-record.md:61,65`
- **Summary:** a re-run killed by a shortage, runner crash, memory-pressure stop or a farm attempt with no verdict leaves the first measurement standing. A touched package then fails on one measurement taken under the load that killed its re-run, which contradicts D3's own rationale that one measurement is not stable enough to fail on.
- D4 then halts it as budget-only, and its way forward ("cut the package's tests") is wrong for an environment stop.
- An unjudged-style halt would fit, with resume as the way forward.
- **Evidence:** `decision-record.md:61`, `:65`, `:75`, `:83`; `internal/verifytree/verify.go:119-136` (the unjudged halt path).

No tool calls made. No throwaway repository created.
