# Approve the new agent policy in lyt, cs and sbone on Neve

`approve-sandbox-agent-policy` · Note · user · done

The orch copied lym's shipped agent policy of `ef2ddaa2b` (tenter v0.13.0: private `/tmp` and home, read-only `~/.nuget/packages`) into the `_tenter/` of each sandbox hub's Bolt checkout and pushed it.
A tented start in those hubs is refused until the operator approves the changed copy on the machine.

From a host shell on Neve, outside any lym session:

```
cd /home/knatte/Code/lym-test-LYMHUB/lym-test && lym tenter approve
cd /home/knatte/Code/lym-csharp-LYMHUB/lym-csharp && lym tenter approve
cd /home/knatte/Code/lym-sandbox-onerepo-LYMHUB/lym-sandbox-onerepo && lym tenter approve
```

The running trial `trial-step3-rerun-cs-sbone` needs the `cs` and `sbone` approvals before its step 3 rerun.
