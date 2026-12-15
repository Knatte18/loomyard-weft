---
round: 2
focus:
  - "internal/tenting/replacedline.go: does replacedPathLine build its opening from the package constant Program (internal/tenting/tenting.go) rather than a repeated literal, and does its doc comment state correctly how the pane line opens under lym (host command, then Program)?"
  - "internal/shuttleengine/loginreplaced.go and internal/shuttleengine/accountrelaunch.go: after lym relaunches a session in the same strand (relaunchUnderAccount), can an end line left on the visible pane by the earlier start make a later unrelated death read as login-replaced and suppress the API-error stall's transient re-step? Check that wait_test.go has a row for this case."
  - "internal/shedadapters/bouncer.go judgeDiedError, the Burler review and fix died paths, websterengine MasterDiedError and weaverengine strand verdict: which producers of a tented session's death name the login-replaced cause, and is any producer left out without the change description saying so?"
  - "internal/shuttleengine/wait_test.go TestRun_Wait_Classification: do the new rows' pane captures show the line a real pane holds under lym (`lym tenter: ...`)?"
  - "internal/shuttleengine/loginreplaced.go endedOnLoginReplaced: is a failed pane capture logged at a level that appears in the durable trace?"
---

Round 2 re-reviews the fixes for the round-1 findings. The pane-line versus halt-reason question is the parent's ruling and is not a focus item.
