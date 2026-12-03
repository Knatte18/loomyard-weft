---
round: 1
focus:
  - "In claudeengine's AccountOverview and ShowAccounts, how do letters.listed, letters.hubLetters, lettersOf and hubLettersText behave with an empty or unset account_letters, with listed letters that the machine maps to no registered account, with several letters on one account, and with an account that carries no letter while the list is empty? Does each case match the amended board entry in both views?"
  - "Trace every consumer of AccountOverview, including the board README rows, the beam window, lym beam status and any non-view caller: does dropping accounts change the Next pick, the warnings, the empty-table rendering or any decision that needed the full registered set?"
  - "Does lym claude account show list every registered account by number and make plain which ones the hub's letters map to, including the admission wording for an account marked as not the hub's, with an empty account_letters and with a list set?"
  - "Do the changed doc comments, package docs, command help, docs/reference/claude-accounts.md and any other repository text describing these views agree with the code as the diff leaves it, and is any description of the old every-registered-account behaviour left stale?"
  - "Check the change description's claims, its Merge danger door and blast radius, and the Root-Cause trailer against the diff."
  - "Do the changed tests in accountverbs_test.go check what their names and doc comments state, with expected values independent of the code under test?"
---

Seed focus for round 1.
The answer key is a decision record alone, so the amended board entry under `## Goal` is the measuring stick.
