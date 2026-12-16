```yaml
lens: leanness
outcome: reported
```

Task: the leanness review of the decision record and support log, looking for content to move or cut.

1. **MEDIUM, `## Open risks`: neither bullet is a question for the parent.**
   - The first bullet says the trial `area-trial-sandboxes-round-3` does not depend on this run. That is a scope fact. Fold it into `## Scope`'s Out line on `env -C` or cut it.
   - The second bullet, a sandbox whose dobby is down, repeats `## Auto-mode assumptions` bullet 2. Cut it.
   - Evidence: the prompt reserves Open risks for questions only the parent can settle, such as an outdated entry, a conflict with another run, or doubt about what the task is for.
   - With both bullets gone the section is empty. An empty section is valid, or it can carry one line saying no risk is open.

2. **LOW, `## Constraints`: the PATTERN bullets repeat the decisions.**
   - The bullets for `PATTERN-cwd-resolution`, `PATTERN-cli-cobra`, `PATTERN-child-processes`, `PATTERN-config-layers` and `PATTERN-tent-exits`/`PATTERN-agent-addressing` each restate a decision. D2 and D7 already cover host resolution, D1 and Scope cover cobra, D7 covers the child process, and D4's Bound covers categories from `ConfigSpec`.
   - Completeness test: the plan writer loses nothing if they go, because every rule they carry already sits in a decision.
   - Keep the `PATTERN-strand-broker` bullet, which says why the PATTERN change is needed, and the four Fact bullets.

3. **LOW, `## Scope` Out list: each item is said twice.**
   - "Starting or stopping a sandbox's dobby or orch … see D4" and the bullets on code, git, `_tenter/` and `creel` restate D3's and D4's Bounds.
   - Fix: keep Scope's Out list as the one statement and drop the restatement from the decisions' Bounds, or the other way round. Of the decisions' Bounds, D3's names what no row writes, so keep that one and shorten Scope to a pointer.

4. **LOW, `## Auto-mode assumptions` bullet 1: process narrative.**
   - "no operator reviewed it" is about how the record was made, not about the design. The support log's question ledger Q3 already records the self-pick. Cut it.

5. **LOW, `## Notes for the plan writer` bullets 1 and 3: they repeat D2 and D7.**
   - Bullet 1 restates D2's use of `sandboxhub.Permits` on the placed name. Bullet 3 sets the detached broker start against D7's synchronous child, which D7 already states.
   - Keep bullet 2, which places the table so the broker imports no CLI package. Cut bullets 1 and 3.

6. **Emphasis, not exclusion, `## Constraints`' last bullet: tented text reaches the sandbox's untented sessions.**
   - This is the design's main remaining exposure.
   - The sandbox's orch is untented, and so are its dobby's prime agents under full autonomy, such as the triage agent and the answerer. All of them read board text a tented caller writes.
   - It sits as an unnumbered constraint with no bound attached. It belongs as the stated Bound of D3's write rows, the edge it comes from.
   - The board-scope or bound-breaker lens may want it raised to the parent as a `decision` question.

7. **Emphasis, D3's Rationale: one claim was not checked.**
   - "the sandbox's dobby takes the task once the board holds it released" was not checked in exploration.
   - Outside my lens. The walkthrough or bound-breaker lens should test it.

Further tool calls: none.
