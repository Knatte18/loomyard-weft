# Inside an area, read no Claude usage records of other hubs

`area-usage-other-hubs` · Task · bug, shuttle, claude · running · Code-Burler-Review

## What was seen

On the sandbox hub `lyt`, after `area-boot-on-lyt` landed, `lym area start` succeeded and `lym beam start` failed inside the area:

```
lym beam start: prime: shuttle: prepare run: claudeengine: read the usage record of account 1 in
/home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/claude: acquire read lock: acquire read lock:
open /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/claude/usage/1.json.lock: permission denied
```

`claudeengine.(*Claude).recordedHubAccountDirs` (`internal/shuttleengine/claudeengine/machineusage.go`) returns the Claude account directory of every hub in the machine's hub record.
Outside an area it skips area hubs; inside an area (`records.Inside`) it skips none,
so an area session reads the older per-hub usage records of every other hub on the machine.
Taking the read lock creates or opens a `.lock` file there, which the area contract grants no write on, and should not.

## Work

Inside an area, read usage only from what the area may reach:
the machine-wide account directory and the area hub's own account directory, never another hub's.
Either skip every other hub's directory inside an area, or read another hub's records without a lock file when that read is allowed; choose the narrower change.
Keep the outside-area behaviour as it is.

Delivers: `lym beam start` inside an area gets past the account usage read, with no new grant in the area contract.
