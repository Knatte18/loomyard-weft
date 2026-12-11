```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: I challenged the reviewer proposals the fixer carried out by building cases where they go wrong.

**F5 (D2's new `CLAUDE_CONFIG_DIR` paragraph) — BLOCKING**
- **Changed text:** D2 now says "A tented code run gets `CLAUDE_CONFIG_DIR` set inside tenter to the `account_dir` it passes". D2 also says the value includes "the default account's `~/.claude`".
- **Summary:** a code run on the default account would export `CLAUDE_CONFIG_DIR=~/.claude`, which moves Claude Code's `.claude.json`. lym avoids this on purpose by unsetting the variable for that account.
- **Evidence:**
  - `internal/shuttleengine/claudeengine/accountenv.go:46-48` says "unset makes the line remove the variable, for an account on Claude Code's default directory. Setting it there would move Claude Code's `.claude.json`."
  - `claudeengine/doc.go:243-244` says the same.
- **Fix:** the paragraph must export the directory for a numbered account and unset the variable for the default account, as launch lines do.

**F5 (D2's new registry refusal) — MEDIUM**
- **Changed text:** "A start refuses an account directory that is neither the default account's nor a numbered account in lym's account registry".
- **Summary:** inside a closed area, every account's config directory lies under the area's own directory, as `claude` or `claude-<n>`. Those are neither `~/.claude` nor `~/.claude-account<n>`, so read literally, the check refuses every tented start in a closed area.
- **Evidence:** `claudeengine/doc.go:247-249` says "Inside a closed area every account's config directory lies under the area's own. It is `claude` for the default account and `claude-<n>` for a numbered one."

**F9 (D8's fail-closed rule) — BLOCKING**
- **Changed text:** "A sender whose namespace, peer process or pane's launch record cannot be read counts as tented." D8 also says a receiver whose record cannot be read counts as untented.
- **Summary:** off Linux, creel resolves identity from the environment (`resolveFromEnvironment`) and has no namespace to read. Every sender then counts as tented and every receiver as untented, so creel refuses every post to a strand off Linux, even with tenting off. On Linux, a program sender in no pane, such as the dobby, has no "pane's launch record". Read literally, it fails closed too, so D7 counts its knock-offs.
- **Evidence:**
  - `internal/creelengine/identity.go:65-66`: `if goos != "linux" { return resolveFromEnvironment(...) }`.
  - `internal/tenting/tenting.go:72`: `const hostOS = "linux"`.
  - The Scope's Out list says "with `shuttle.tenting` off, every path behaves as today".
- **Fix:** limit the fail-closed rule to Linux, and treat "in no pane" as a known state rather than an unreadable one.

**F4 against F12 (D8's program-sender rule against D8's Bound) — MEDIUM**
- **Changed text:** D8 now says a program-signed sender is tented when "it runs in a strand's pane whose session's last launch was tented". D8's Bound still says lym's programs relaying a tented strand's text, "such as the decision mail `<shortname>:LOOM` sends ... for `lym loom decision add`", remain an open channel.
- **Summary:** `lym loom decision add` runs in the tented orch's pane. Under the new F4 rule, if the verb posts as LOOM from that pane, D8 refuses that mail to an untented run. Then the Bound's example of a remaining channel is wrong, and parent decisions to untented runs stop with no way forward named.
- **What to check:** whether the LOOM mail goes out from the verb's process or from a daemon outside the tent. Then either drop LOOM from the Bound or state the refusal.

Tool calls I made, none of which my context already covered:
1. I grepped `CLAUDE_CONFIG_DIR` handling in `claudeengine` and `tenting`, to test whether F5's proposal fits the default account.
2. I read `accountenv.go:35-60` and `doc.go:236-250`, for the exact wording on default-account unsetting and on closed-area account directories.

I created no throwaway repositories.
