# Guard the shared account links around tented sessions

Registering a Claude account links `settings.json`, `plugins` and `CLAUDE.md` of `~/.claude` into the account directory.
The agent policy grants a tented session write on that directory, since Claude Code writes `.claude.json` there through a rename.
With that grant the session could replace a link, so a later host session on the account would load a planted plugin or hook.
A link cannot be made read-only, so the start guard refused every tented start on a registered account.
That guard now accepts the links and checks them itself instead.

## What changes

- `shuttleengine.Launch` and the run record carry `GuardedLinks`: each link the engine shared into the account directory, the shared entry it must name, and the command that makes it again.
  The Claude engine names, for a numbered account, each shared entry `~/.claude` holds that the account holds as a link or lacks.
  An entry the account holds as a file or directory of its own is not a shared link and stays a guarded path as before.
- Before a tented launch, and before a restart into tenter, `checkSessionStart` refuses while a link does not name exactly its shared entry.
  The refusal names the link, what stands there, and `lym claude account register <n>` as the way to make it again.
- The check start then probes each link's shared entry in place of the link.
  Every other guarded path, such as the account's `.credentials.json`, still refuses the start when the tent could write or redirect it.
- When a tented session's run ends (`finalize`, after the strand cleanup) or the stop verb removes its strand (`stopRecorded`), each link the session removed, replaced or retargeted is removed and linked again.
  Each repair is logged at Warn and sent through the runner's notifier, which mails the session that started the run.
  The line names the session and strand, the link, and what stood there.
- `internal/shuttleengine/doc.go` and `internal/shuttleengine/claudeengine/doc.go` describe the guard.

## Design decisions

- A link counts as intact only when its own recorded target is exactly the shared entry, so a chain through another link is refused.
- A shared link the account lacks is named too, because a tent could create the entry there.
  A tented start on an account registered before `~/.claude` held that entry is refused until the account is registered again.
- The repair runs after the run removes its strand, so a session that keeps re-planting cannot undo it.
  A run that ends with its pane kept, or an interrupted stop that leaves the strand to its caller, is repaired at the run's end anyway.
  A session still alive then is caught by the next start's check.
- A revived strand and an opened session get the start check through their launch only where it already ran:
  a revival never probed the account's files, and an opened session has no run record whose end triggers the repair.
  Both are left as they were.
- The remaining window, a host session started on the same account while a tented one has a link replaced, is accepted.
- `run.go` and `wait.go` keep their line counts under the file-length ratchet:
  `run.go` drops an empty comment line between two paragraphs, and `wait.go` declares `cleaned` and `strandRemoved` on one line.

## Tests

- `TestRunner_ChecksSharedAccountLinksBeforeATentedStart` covers intact links probed at their targets, a retargeted and a removed link refusing the start, and another writable trusted path still refusing it.
- `TestRunner_PutsBackSharedAccountLinksAfterATentedSession` covers a retargeted link, a link replaced by a directory, a removed link and a link replaced by a file through the stop verb, each put back and reported.
  It also covers intact links reported by nothing and an untented session's links left alone.
- `TestPrepare_WritesArtifactsAndReturnsConsistentLaunch` pins the links a Claude launch names.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
