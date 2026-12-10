---
round: 2
focus:
  - "internal/shuttleengine/tentingrestart.go restartOnTentingChange and internal/shuttleengine/accountrelaunch.go relaunchUnderAccount: when the tenting switch changes and tenter's check would refuse the start (for example over an unapproved _tenter/), does any path stop the session, end the run as died, or (through orchengine's restartOnTentingChange and orchcli relaunchStrand) remove the orch's strand before the refusal is known? Settle whether the refusal leaves the session running and surfaces the tenter approve way forward."
  - "internal/shuttleengine/tentingrestart.go restartOnTentingChange: is a run whose engine does not implement SessionResumer (such as codex) or whose record has no SessionID ever stopped by a tenting switch change? Settle whether such a run is left alone rather than ended as died."
  - "internal/tenting/tenting.go ForAgent and its placeholders: Bolt's checkout (_bolt) has a .git file whose gitdir points into the weft repository's common dir, where .git/hooks and .git/config live. Settle whether a shared _tenter/ grants file can name that directory through a placeholder so those paths can be made read-only in every confinement, and whether docs/overview.md, the shuttleengine doc.go, template.yaml and _lym/landing/summary.md describe the route that is actually built."
  - "internal/reedengine/hold.go RelaunchSpec and RelaunchStrand, with internal/shuttleengine/accountrelaunch.go relaunchUnderAccount: when a relaunch moves a session into or out of tenter, does the strand's warning (@lym_warn) follow the relaunched launch's Warning?"
  - "internal/claudecli/machine.go operatorLaunchInTenter: when tenting.ForAgent fails on an unparsable _tenter/grants.yaml or unreadable git common dir, does the operator's session start unconfined, while the runner refuses the same case? Settle whether only a missing tenter or unreadable switch may start unconfined."
---

The first three entries cover the BLOCKING defects that gate round 1; the last two cover the remaining MEDIUM design defects.
