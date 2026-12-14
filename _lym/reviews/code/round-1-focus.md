---
round: 1
focus:
  - "internal/boardengine/outsidesteps.go (gateTestCall): the captured words run to a backtick or the line end. Settle what gatecli.RefusesRunAgentCall gets for a call written in running prose, outside a code span, followed by more words or punctuation, inside a fenced block, with a trailing shell comment or line continuation, or wrapped across lines; check both missed warnings and false ones, including a body that only quotes or forbids a refused call."
  - "internal/gatecli/cli.go (RefusesRunAgentCall): settle whether it judges a call as the verb itself would, by comparing how run.go builds its testRequest and which refusals or defaults apply before tmuxTierRefusal (--card, --gate, --tier and --upto forms, args after --, unknown flags), and whether Command() is safe to build and parse from the board path."
  - "Boards that write task entries: settle which callers of boardengine.New set Config.GateCallRefused (boardcli including serve, loomcli's hub board for raddle filing, retrocli, others) and whether any path on which a task body is filed or changed stays silent where the answer key asks for a check at scoping."
  - "Answer key fit: the goal asks to check at entry scoping for whole-tree tmux-tier calls asked of a run agent and to refuse or reroute them there. Settle whether a warning on a board write meets that, including entry scoping steps that run no board write or do not surface the warning, and skills or stencils that describe what a board write warns about."
  - "Warning plumbing: settle whether addedStepsWarnings still keeps or repeats warnings correctly now that two warning kinds are joined into one string (a prior body that warned for one kind, an unchanged body with a kind change), and whether the doc comments and doc.go text on StepsWarning, Config.GateCallRefused and the joined lines match what the code does."
  - "Tests: settle whether the new tests in internal/boardengine/outsidesteps_test.go and internal/gatecli/cli_test.go cover the boardcli wiring in gatecall.go, including a gate config that does not load, and whether they would fail if that wiring were dropped."
---

Seed focus from the single commit in range (a warning on board writes, judged by the gate's own tmux-tier rule).
The decision record holds only the Goal; its Decisions and Acceptance criteria sections are empty.
The prompt calls the record a list of artifact paths, but the file is the record itself.
