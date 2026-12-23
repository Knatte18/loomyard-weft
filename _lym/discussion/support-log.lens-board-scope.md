```yaml
lens: board-scope
outcome: reported
```

Task: check the record's fit with the board (lens board-scope).

**Findings**

1. **MEDIUM, class `decision`. D18, D19 and support log Turn 1: "Scribe's new skills are out as version 1.1.0" contradicts the entry.**
   - The entry (revised 2026-12-23T07:55:50Z) says to check the two lint findings "against the new scribe skills first, which are not landed yet". It also lists the new skills as something loomyard's own rewrite still waits for.
   - The installed scribe 1.1.0 files date from 2026-12-22 15:28, before that revision. The record shows no evidence that 1.1.0 is the version the entry means. D18's limits and D19's rule rest on it.
   - Question for the parent: is scribe 1.1.0, installed on 2026-12-22, the new skill set the entry waits for, or is another version coming that the limits and the naming rule must be checked against?

2. **MEDIUM, ordinary. D14, D8 against operator point 7: the closing session for renames has no stated skills, model or effort.**
   - Point 7 says "every agent loads the relevant scribe skills, every single one".
   - D8 covers the coordinator, leads, workers and checkers. D14 adds "one fresh session [that] takes the rename requests", which is none of D4's four roles. No decision gives it skills, a model or a readback.
   - Fix: make it a named role, or a worker block under D8 and D10.

3. **LOW, ordinary. D6 against operator point 6: the Haiku default covers more than the operator named.**
   - The operator said "existing, short docstrings of symbols". D6's `docstring_short` takes any existing comment block of at most 5 lines, and it adds "Comments inside functions count by their block's length like docstrings".
   - A WHY comment inside a function is not a symbol's docstring. The rationale's "The first four rows are the operator's defaults" therefore overstates the match. `doc_large` is also only an operator example, not a default.
   - Fix: state the widening under `## Auto-mode assumptions`, or send non-symbol comments to the long kind.

**Goal points of the entry**

| Point | Status |
|---|---|
| 1. Command files a finished draft task | Met (D2). Two tasks follow the entry's own "Two campaigns" proposal and are flagged as an assumption |
| 2. Interactive `sampler`; scope and pilot before any sub-orchestrator | Met (D3, D12) |
| 3. Pilot first, showing quality and correctness | Met (D12) |
| 4. No Code-Review; spot checks informed by the pilot | Met (D2, D12, D13) |
| 5. Operator chooses model and effort, broadly if wanted | Met (D5, D6) |
| 6. Defaults | Met, with finding 3 |
| 7. Every agent loads the scribe skills | Met but for finding 2 |
| 8. Operator goes through the Sketch before promotion | Outside the record; a step after this run, nothing contradicts it |
| Shape: Opus coordinator, about six Sonnet leads in own windows, up to 20 workers, one worker per file, 75k and 200k targets | Met (D2, D4, D6, D7). Leads start through `lym rewrite lead`, which uses the same runner as `lym shuttle run` |
| Past faults: skills, effort, block size, shared files | Met (D8, D9, D7, D10) |
| Mechanical proof per language | Met (D11) |
| Two campaigns, code first, renames last | Met (D2, D14) |
| Resume, also on another account | Met (D15) |
| Meeting other runs at landing | Met (D16) |
| Wider scope than scribe's ordinary rule | Met (D3) |
| Issue #536, items 1 and 2 | Met (D18, D19), subject to finding 1; the gap for bare names is stated |
| Issue #536, item 3 | Left to loomyard's own rewrite, as the entry says |
| Not in this task: rewriting a repository, changing scribe | Respected in Scope |

**Entries, peers and parent commits**

- `session-windows-and-env` (draft): also touches how sessions are launched and shown. No conflict.
- Project `test-cut` and its tasks: loomyard's own rewrite waits for them, and `--depends-on` can carry that wait. No conflict.
- `codex-engine-parity` (parked note): D8's Claude-only limit fits its own way out, which is to record a seat as Claude-only. No conflict.
- `weaver-takes-added-cards`: none.
- Peer `dobby-pass-wave-followup-a0c69b`: driver liveness, overlapping only in the `shuttleengine` package. None.
- Peer `peer-one-opt-in`: gate farm approval by its board entry; I did not read its record. None seen.
- Peers `dobby-pass-wave-c21aa2-decisions` and `heddle-launch-la-followup-a3d1c9`: judged by title and changed paths only. None seen.
- Parent commits: `lym loom peers` lists none.

**Decision notes:** the board holds no `Decision for repo-rewrite:` note, and the record has no `Added after Discussion` entry. There was none I could not reach.

**Tool calls**

1. `lym board list`, filtered: to see whether a decision note or a newer revision had appeared since the writer read the board.
2. `lym loom peers`, condensed: to see whether a peer or parent commit had appeared since the writer's read.
3. `lym loom peers show dobby-pass-wave-followup-a0c69b --record decision`: my context held only that peer's title and paths, and it changes `internal/shuttleengine`, which D8 also touches.
