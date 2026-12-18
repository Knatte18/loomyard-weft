# Approve the new agent policy in lyt, cs and sbone on Neve

`approve-sandbox-agent-policy` · Note · user · done

The orch copied lym's shipped agent policy of `ef2ddaa2b` (tenter v0.13.0: private `/tmp` and home, read-only `~/.nuget/packages`) into the `_tenter/` of each sandbox hub's Bolt checkout and pushed it.
A tented start in those hubs is refused until the operator approves the changed copy on the machine.

From a host shell on Neve, outside any lym session:

```
TENTER_CONFIG_DIR=/home/knatte/Code/lym-csharp-LYMHUB/_bolt/_tenter lym tenter approve
TENTER_CONFIG_DIR=/home/knatte/Code/lym-sandbox-onerepo-LYMHUB/_bolt/_tenter lym tenter approve
TENTER_CONFIG_DIR=/home/knatte/Code/lym-test-LYMHUB/_bolt/_tenter lym tenter approve
```

`lym tenter approve` reads its config directory from `TENTER_CONFIG_DIR`, not from the working directory.
The running trial `trial-step3-rerun-cs-sbone` needs the `cs` and `sbone` approvals; its two trial runs halted on the refusal and wait for them.
