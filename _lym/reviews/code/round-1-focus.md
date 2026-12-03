---
round: 1
focus:
  - "internal/shellguard/rows.go, the computed-rm row: does the new pattern still match every expansion among rm's own arguments, across quoting, escaped quotes, separators inside quotes, backslash-newline continuations, redirections, substitutions, nested shell scopes and several rm commands on one line, measured against what the old pattern denied and what issue #381 asks for?"
  - "internal/orchengine/watcher.go and state.go: after the colour steps are removed, does every bind, reload, resume and compaction path still reach the right next step, including a persisted state file holding a removed reload step value or the removed fields?"
  - "internal/creelengine and internal/creelcli: with the color command gone from the closed set, what happens to an already journalled color inject at delivery, journal fold and expiry, and does that match what the change description claims?"
  - "Leftovers of the typed colour: do comments, test fixtures, docs, config keys or symbols outside the changed hunks still describe or depend on lym typing /color, for example in internal/loomcli driver tests and internal/shuttlecli smoke tests, and is anything that only fed the removed steps still present?"
  - "Removed and rewritten tests in internal/orchengine and internal/shuttleengine: did any assertion about behaviour that survives the removal (reload sequencing, startup waits, clear and plugin reload, session identity) get dropped or loosened along with the colour assertions?"
  - "Commit b10969489 in internal/creelengine/peer_linux.go: is it licensed by the amended board entry, is its handling of the pidfd errors correct, and what test holds it?"
  - "_lym/landing/summary.md: do its claims and its Merge danger door and blast radius cover everything the diff can break across orchengine, shuttleengine, creel and shellguard?"
---

Seed pass over the diff from the review base.
The answer key is a decision record alone, with two parts under `## Goal` (the session colour removal and issue #381) and no added entries.
The entries come from the commit list, the diff stat, the change description and a repository search for colour references; none of them has been judged.
