# Approve the host git policies of the cs and sbone hubs

`approve-cs-sbone-git-policies` · Note · user, tender · done

Run from a host shell:

```
TENTER_CONFIG_DIR=/home/knatte/.local/state/lym/tenter-git/45dd7944 lym tenter approve
TENTER_CONFIG_DIR=/home/knatte/.local/state/lym/tenter-git/d681b0d4 lym tenter approve
```

The first is the cs hub, the second the sbone hub.
The trial area-trial-sandboxes-round-3 waits on both: its cs and sbone runs stay paused until they pass.
Tell the orch once done.