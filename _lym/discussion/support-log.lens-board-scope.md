```yaml
lens: board-scope
outcome: reported
```

Lens: board-scope. I checked how the decision record fits the board entry, the peers and the board's notes.

**Findings**

- **LOW, Notes for the plan writer / D6 (class `scope`):** the entry's "How to run it" asks for each package to go to its own subagent in the plan's batches. The record splits `internal/gatecli` across cards by concern but never says that each package, or each concern group, is handed to its own subagent. Evidence: the entry body says "hand each package to its own subagent in the plan's batches". The record's Notes say only "split it over cards by concern … with the rig card first". Fix: add one note line saying each package's cards go to their own subagent in the plan's batches.

No other contradiction with the board.

**Goal points of the entry**

- Replace the narrow tests of both packages with a few broad flows (D1 to D5): met.
- Map each package's rules (D2's families; D1 for `reportengine`): met.
- Move each rule into a pure function with a table test, in the package or a core package beside it (D2, home `internal/gatecore/`): met.
- One shared rig per package (D3): met.
- A few broad flows proving reads, decisions and actions wire together (D4): met.
- Delete narrow tests, re-checks of lower packages, and wording or past-finding tests (D5): met.
- Delete helpers and fixtures nothing uses (D5): met.
- A package may need only a fold, planned lightly (D1 for `reportengine`): met.
- Done when, no rule left untested (D5, D2 acceptance criteria): met.
- Done when, the change description gives test lines and tier1 git calls before and after (D7): met. `reportengine` is stated as having no tier1 test, with that reason.
- Done when, every gate passes (D1 acceptance criterion): met.
- How to run it, a subagent per package: only partly met (the LOW finding above).
- One deletion card per package, working from the redundancy list, cards only for flows and core rows (D6): met.
- The redundancy run uses tier0,tier1 tags, adds tier2 where present, writes to `.scratch`, and is not committed (D6): met. It adds tier2 for `gatecli` because `internal/gatecli/scope_test.go` holds a tier2 test, which the writer's per-file tier listing showed.

**Entries, peers and parent commits checked**

- `farm-keep-runs-on-septim` (Darn-Write): this is a conflict. Its done-when adds a tier0 farm-first table row and a tier1 farm-kit test, and it edits `internal/gatecli/farmchoice.go`. Those collide with D4's fold of `internal/gatecli/farmchoice_test.go` and D3's move of the farm helpers. The record already raises this under Open risks as a question for the parent about ordering, so it is no new finding.
- `farm-gate-drops-update-files`: no conflict. It depends on this task and changes gate behaviour for `-update` on the farm. It is already ordered after this task, and the record changes no behaviour.
- `test-cut-cli-misc`: no conflict. It owns `cmd/lym`, drift, farmserve, orch and beam, and its record cites `internal/gatecli/report.go` only as a fact about production.
- `test-cut-shuttle`, `test-cut-webster`, `test-cut-reed`, `test-cut-dobby-batten`, `test-cut-board-creel-slack`, `test-cut-shed` and `test-cut-loom-plan`: no conflict. Each is a disjoint package set. Their `gatecli` mentions are facts about production code, not test edits.
- `test-cut-landing-fabric`: no conflict (landing, fabric and git layers).
- `finalize-read-sharing` and `tent-policy-agent-cache`: no conflict. Neither changes a path in `internal/gatecli`, `internal/gatecore` or `internal/reportengine`.
- Parent commits: `lym loom peers` listed none.

**Decision notes**

- The board list held no `Decision for test-cut-gate-report:` note, so there was none to read.
- The record has no `Added after Discussion` entries.
- I did not read the project entry `test-cut` (P4). It is not a decision note, and the call budget went to the touching entries first.

**Tool calls**

- Grepped the `farm-keep-runs-on-septim` weft record for gatecli and test mentions. My context held only the non-weft copy, and I needed to confirm which tests that peer adds in `gatecli`.
- Ran `lym board get` for `farm-gate-drops-update-files`. My context held only its list line, and I needed its body to check for a design conflict with this task.
