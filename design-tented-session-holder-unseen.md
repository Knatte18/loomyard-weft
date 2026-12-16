# The resume check finds no holder for a live tented session

`tented-session-holder-unseen` · Task · bug, claude, shuttle · starting · Worktree-Create

Depends on: [`darn-live-session-read-dead`](design-darn-live-session-read-dead.md)

`SessionHolder` and `CheckResume` in `internal/shuttleengine/claudeengine/resume.go` look up a registry entry's pid in the host's PID namespace. A tented session registers its pid inside its own namespace, so from the host the lookup finds no holder and a resume is not refused while the session lives.

Reading every such entry as held would block each resume after a leftover entry. A fix could find the host process whose `/proc/<pid>/ns/pid` matches the entry's `pidDomain` and whose last `NSpid` is the entry's pid.

Found from the code while fixing `darn-live-session-read-dead`; no double resume has been seen.