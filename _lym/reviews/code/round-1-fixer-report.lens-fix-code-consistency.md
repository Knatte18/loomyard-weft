```yaml
lens: fix-code-consistency
outcome: reported
```

Task: checked that F1's rewrite of `_lym/landing/summary.md` agrees with the code and sibling records (lens fix-code-consistency).

Findings whose set I left unchecked: none. I reran F1's set, every site that turns on or names Remote Control.

1. **LOW**
   - Changed text: `_lym/landing/summary.md`, Design decisions: "and any agent through the RC button's typed `/remote-control <name>`".
   - Summary: the list of ways lym names a Remote Control session omits `lym orch rc-on --strand <name>`, which types the same named command without the button.
   - Evidence: `internal/orchcli/remotecontrol.go:182` `turnOnRemoteControlForStrand` ("for the strand strandName of any hub on this machine") forms the name through `remoteControlSessionName` and queues it with `injectRemoteControl`. The verb is wired at `remotecontrol.go:447`. The claim "lym names every Remote Control session it starts" still holds.

2. **LOW**
   - Changed text: same section, "Where the title came from is not known, and a Remote Control session turned on outside lym, which lym does not name, is one place it may have come from."
   - Summary: the decision record still gives the account the fix replaced.
   - Evidence: `_lym/discussion/decision-record.md:15` says "most likely came from Claude Code's own display, such as the Remote Control session list, which lym does not set". The record is outside the fixer's write surface, and its "Change no code" ruling is unaffected.

The other changed claims agree with the code. The launch and resume lines carry `--remote-control` only from `Spec.RemoteControlName`. A revived line keeps that argument only while `orch.remote_control` is on (`internal/orchengine/revival.go`).

I created no throwaway repository.

Tool calls:
- grep for remote-control sites across `internal` and `cmd`, and for sibling records under `_lym`: my context held only the files the finding named.
- grep of `decision-record.md` and read of `revival.go`: neither was in my context.
