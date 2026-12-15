---
round: 1
focus:
  - "Leftover references: grep the whole repo (code, docs, doc.go, comments, tests, board/records) for DeathCauseLoginReplaced, ErrAgentDiedOnLoginReplaced, LoginFileReader, endedOnLoginReplaced, EndedOnReplacedPath, restartAheadOfLoginExpiry; does any survive that the goal lists for removal?"
  - "internal/shuttleengine/loginrestart.go and claudeengine/loginrenew.go: is restartAfterLoginFailure kept intact and still correct, and does the large loginrenew.go shrink remove only logic tied to the removed paths rather than live renewal behaviour?"
  - "Deleted tests (accountrelaunch_test.go, wait_test.go, loginrenew_test.go, multillm_test.go): do the remaining tests still cover the surviving behaviour, and does any test now assert less than its name says?"
  - "shedadapters bouncerdied.go and multillm.go: after removing the ErrAgentDiedOnLoginReplaced wraps, do the error paths and wrapping of other causes stay unchanged?"
  - "Doc and comment edits (shuttleengine/doc.go, shedadapters/doc.go, claudeengine/doc.go, dobbyengine/doc.go, logins.go): do they describe the code as it now is and follow the repo comment conventions, with no stale mention of login-replaced death?"
  - "wait.go, run.go, accountrelaunch.go changes: is any removed field, parameter or branch still needed by a caller, and does the diff stay within the goal's scope?"
---

Seed focus from the diff stat and the decision record goal. The record has no Rulings section.
