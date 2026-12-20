---
round: 1
focus:
  - "internal/configcli/configcli_integration_test.go, the new board re-render step against the deleted boardrefresh_integration_test.go: is every row, assertion and environment setting kept, and is the README and autonomy page path still the one the deleted test checked (boardDir against fabriclayout.BoardDir)?"
  - "Same step, now on a hub that earlier steps have written to: can each row still tell a re-render from no re-render, and does each write still change the value it names, given the machine, local, default and Bolt layers those steps leave behind?"
  - "The step's place and isolation in TestConfigOverRealHub: what state does it inherit and what does it leave for the Seed-Child step that runs after it, including untracked board files, layer values, the installed beam mode reader and the skip variables? Do its comments describe this truly?"
  - "The profiles.yaml restore added to the retired-keys reconcile step: does it restore everything a later step relies on, including what reconcile wrote or committed in the Bolt checkout, and does it leave that step's own checks as strong as before?"
  - "Scope against the record: across internal/configcli's test files, does any other test or subtest still build a hub, pair, repository or worktree that could be folded into a kept flow?"
  - "Scope's Measure section: are the package's processes, git calls and top-level test counts stated before and after in the change description, measured as the record says, and does the drop match what the record asks (or does the description say the fold sheds little)?"
---
The diff is one commit that removes one top-level test and its own hub build, and runs its rows as a step of the real-hub flow.
The main risk is that the rows now run on a hub carrying earlier steps' state rather than a fresh one.
