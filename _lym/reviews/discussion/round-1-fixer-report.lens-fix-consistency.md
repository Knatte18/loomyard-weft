```yaml
lens: fix-consistency
outcome: reported
```

Lens: fix-consistency. I checked the change set against the sibling text it touches in the decision record and the support log. I found one MEDIUM and four LOW.

**MEDIUM — D1 "shows the exact commands it would run" against the new D3 apt order**
- D3 now shows `sudo apt-get install ... <packages>` naming every missing and below-floor package before the prompt.
- After the yes, D3 re-queries the candidates and leaves out packages with no candidate, or with a candidate below the floor. The install that runs can then differ from the one shown, and with no package left it does not run at all.
- D1 still says the verb "shows the exact commands it would run". Either D1 should say the apt install is shown as a list that the candidate check may shrink, or D3 should state that the shown install names the most it may install.

**LOW — the ledger still says agents cannot install, against the new D2 bound**
- support-log.md, Question ledger: "install gate — terminal plus typed yes, no skip flag, so agents cannot install."
- The rewritten D2 bound now says the terminal test guards only against an agent's accidental call. An agent that builds a pty can answer the prompt.
- The ledger was not updated to match.

**LOW — the Turn 3 line on bound-breaker 2 is stale against the new D3 order**
- support-log.md Turn 3: "bound-breaker 2 (one unknown apt package sinks the batch): fixed; candidates queried first, D3."
- D3 now queries the candidates after `apt-get update`, not first.

**LOW — the Turn 3 line on bound-breaker 7 is stale against the new lock-timeout Constraint**
- support-log.md Turn 3: "bound-breaker 7 (dpkg lock on first boot): fixed; `DPkg::Lock::Timeout`, D3."
- The new Constraint says "The verb rests on no wait: a lock still held fails the apt step". The timeout no longer fixes the first-boot lock; D3's handling of a failed apt step does.

**LOW — the ledger names only Go as having no route**
- support-log.md Question ledger: "Resolved (auto-pick): Go gets no install route; its item names the docs."
- D4 now also gives dotnet, node and npm no route, and drops `python3` from the python row.
- The ledger has no matching entries for these new picks, while Go's twin entry stays.

Outside this lens, for fix-claims: the Constraint dates the noble `tmux` 3.4 version "per packages.ubuntu.com/noble/<package> (2026-12-14)". That day's lookup timed out on tmux, so nothing confirmed the version that day.

Tool calls: none; my context already held every file this lens needed. I created no throwaway repository.
