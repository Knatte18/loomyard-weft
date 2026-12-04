```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change in the diff, find everything that reads or describes it, and report what the diff left wrong.

**Per change, the set found:**

- **`tmuxTierRefusal` message (`internal/gatecli/run.go:405`)**
  - Covered: `cli_test.go` `TestTmuxTierRefusal` asserts the new text.
  - Covered: `doc.go:155-157` was updated.
  - Covered: `detachfront.go:258` `cappedCall` keeps the same condition and reads no text.
  - No other Go, spec, stencil or skill quotes the string.
  - Covered: `burler-template-fixer.md:45-51` still tells a fixer to defer a refusal it cannot clear to the parent, which matches the new "ask your parent".
  - **Not covered:** `doc.go:157` keeps "A `--gate` key that lists the tier is not refused, since `gate.yaml` sets its scope". The new text says no agent session starts a whole tier run. That is false on this hub: `_bolt/_lym/config/gate.yaml:66-67` gives `finalize` tiers 0, 1, 2, 4 and `adopt` tiers 0, 1, 2, both scope all. The run is reachable through `lym gate test --gate finalize|adopt` and through `lym adopt check` (`adoptcli/check.go:449`).
- **`orch-role.md:166-168` new limit**
  - Covered: rendered by `orchrole.go`. No test asserts the prose.
  - **Not covered:** "Ask the operator for that run" sits just above "Under `autonomy: full` no question goes to the operator … `role-autonomy.md` says what takes their place". `role-autonomy.md` has nothing for this case. Its severe-halt classes, item 4 among them ("on GitHub … or on the machine (credentials, disk)"), do not clearly cover a whole tier run.
  - **Not covered:** "only the operator's own shell makes it" is contradicted by the `--gate` key path above.
- **`decision.go` add help (lines 2262-2266)**
  - Covered: no test asserts it.
  - **Not covered:** the `lym loom decision replace` help, which also records calls, gets no matching statement.
  - **Not covered:** the arbiter stencil (`loom-template-arbiter.md:69-71`, 86) records calls with `--by arbiter` and states no such limit.
- **`loom-rubric-code-review.md` new "Do not flag" bullet**
  - Covered: `contracts/stencils/rubric_test.go:54,101,104` checks only the input and base markers, not this prose, so nothing breaks.
  - No other rubric is changed, and the fixer stencils are consistent with the bullet.
- **PATTERN and commit rules**
  - No `## PATTERN changes` are declared and none land.
  - Neither commit carries a trailer, and none is needed.
  - `PATTERN-refusal-way-forward`: the refusal keeps a trailing `way forward:` clause and names no denied step.
  - `PATTERN-config-key-names`: no config key is named.

**Findings:**

1. **MEDIUM, consistency.** `internal/gatecli/run.go:405`, with the same claim at `contracts/orchrole/orch-role.md:167`, `internal/loomcli/decision.go:2262-2266` and `contracts/stencils/loom/loom-rubric-code-review.md:59`.
   - Summary: the new texts say no agent session starts a whole tmux-tier run and "only the operator's own shell makes it". The kept `internal/gatecli/doc.go:157` says a `--gate` key listing the tier is not refused, and this hub's `finalize` and `adopt` keys run tier 2 over scope all from agent sessions.
   - Evidence: `doc.go:157`, `run.go:398` (no gate-key branch), `_bolt/_lym/config/gate.yaml:66-67`, `adoptcli/check.go:51,449`.
2. **MEDIUM, consistency.** `contracts/orchrole/orch-role.md:168`.
   - Summary: "Ask the operator for that run" gives no route under `autonomy: full`, where the next line says no question goes to the operator. `role-autonomy.md` does not cover this case, so a parent under full autonomy, and a fixer told to ask its parent, has nowhere to send it.
   - Evidence: `orch-role.md:169-170`, `role-autonomy.md:1-60` (Settling a halt and Severe halts sections).
3. **LOW, scope.** `contracts/stencils/loom/loom-template-arbiter.md:69-71`.
   - Summary: the arbiter records run calls with `lym loom decision add --by arbiter` and is not told that no call may ask the run's agents for a whole tmux-tier run. The board entry wants decision writers told so that no decision asks for it.
   - Evidence: `loom-template-arbiter.md:69,71,86`.
4. **LOW, consistency.** `internal/loomcli/decision.go` (the `replace` command's help).
   - Summary: `lym loom decision replace` also writes the record's calls, but only the `add` help carries the new limit.
   - Evidence: `decision.go:2259-2266` (add help only); replace way-forward texts at `decision.go:117-125`.

Tool calls:
1. Grep of the repository for the refusal text and tmux-tier wording in Go, markdown and YAML, to find readers the manifest lacked.
2. Grep of the files that grep matched, `rubric_test.go`, `orchrole.go` and the burler or fix stencils, to see whether any test or fixer stencil asserts or contradicts the changed prose.
3. Read of `burler-template-fixer.md` lines 38-56 and grep of `refusal-spec.md`, to check the fixer's refusal handling against the new way forward.

I created no throwaway repository.
