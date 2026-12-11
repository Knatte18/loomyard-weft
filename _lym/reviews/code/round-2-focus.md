---
round: 2
focus:
  - "`RenewLogin` and `runAuthStatus` in internal/shuttleengine/claudeengine/loginrenew.go, called from `restartAfterLoginFailure` in internal/shuttleengine/loginrestart.go: can the renewal command run in a process that is inside a tent (`tenting.Inside` in internal/tenting/tenting.go), for example when a tented loom driver's background loop waits on the run? Do the code comments, internal/shuttleengine/doc.go, internal/shuttleengine/claudeengine/doc.go and _lym/landing/summary.md describe where it runs as the code behaves, including which runs get no renewal?"
  - "The load-turn watch in internal/shuttleengine/loadturn.go and `restartOnTurnEnd` in internal/orchengine/restart.go: what happens to a tented session whose turn ends on a failed login on each of these two paths, and does that match the decision record and _lym/landing/summary.md?"
  - "`refusedResume` in internal/shuttleengine/apierrorretry.go: how is a turn end marked `AuthFailed` handled for an untented session, compared with the handling before the diff and with what the decision record says about untented sessions?"
  - "Repeated login failures, across `RenewLogin` in internal/shuttleengine/claudeengine/loginrenew.go, `loginWatch` in internal/shuttleengine/loginrestart.go and `retryAPIError` in internal/shuttleengine/apierrorretry.go: after an operator runs `lym claude login`, is the session restarted? How often is the renewal command run while it keeps failing, with and without API error re-sends? What do the restarted and noticed flags hold after a Wait attaches anew (internal/shuttleengine/attach.go)?"
---

The entries cover where the renewal runs, the paths around `Run.Wait`, the reach of the `refusedResume` condition and the state kept across repeated failures.
