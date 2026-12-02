---
round: 1
focus:
  - "internal/shuttleengine/claudeengine/accountenv.go and accountrow.go: does every launch, with or without a worktree, resolve to a registered numbered account, never `default`, and unset the directory variable only for a directory that resolves to `~/.claude`? Is a launch with no logged-in account refused naming `lym claude account register`, `lym claude login` and the map key?"
  - "internal/shuttleengine/claudeengine/accountletters.go and internal/hubgeom/accountletters.go: do legacy values read as D1 states (`default` to `auto`, 1 to 26 to a letter that counts as listed, above 26 refused naming the letter list and the setting command), and does the positional default and two letters on one number hold?"
  - "claude.account_letters and claude.account_numbers classification in config.go, template.yaml and internal/configcli/hubwide.go: is the letters key refused in the worktree layer, is the numbers key a Machine key, and is a list write refused when it drops a letter a board entry or beam.yaml names, naming each place?"
  - "Validators in beamsetting, dobbyengine, boardengine, boardcli and claudeengine: do all accept `auto` or a letter, refuse an unlisted letter once the hub sets a list, and name a way forward in each refusal?"
  - "Scope against the decision record: D1's hubreconcile walk and value rename of each board entry's `account` field, and the pick record {letter, number} on the worktree row; does the diff land them or leave them out, and does it add anything the record does not license?"
  - "Tests: check the new tests in claudeengine, hubgeom and dobbyengine against the test-economy bullet for duplicated coverage, tautological expectations and loosened assertions in tests that exist at the base."
  - "internal/heddleengine/glossary.md: does the **account** line read as D3 gives it, and do the diff's docs and comments avoid naming the tooling that wrote the change?"
---

Seed focus drawn from the decision record's Goal, D1, D3 and acceptance criteria, mapped to the largest changed files.
