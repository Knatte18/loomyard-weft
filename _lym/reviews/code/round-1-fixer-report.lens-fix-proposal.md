```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals carried out for F1, F2 and F3.

1. **MEDIUM**: the `liveHolder` comment F1 added overstates what errors.
   - **Changed text:** `resume.go`, "It returns an error, and no holder, when the lookup in the other namespace could not rule the process out."
   - **Evidence:** `PIDInNamespace` skips any process whose `ns/pid` link cannot be read, and returns `0, false, nil` if nothing else matches. That process was not ruled out, yet `liveHolder` returns no error and `SessionHolder` reports no holder. This can happen to a target under the security-module denial the review names, since reading that link is the access-checked step.
   - **Related wording:** the `PIDInNamespace` comment's "It returns an error when the lookup could not rule the process out: …" has the same overstatement. The skip sentence just before it and the list after the colon narrow it.
   - **Narrower wording:** name the two failures, `/proc` not listed or a matched process's status not read.

2. **LOW**: the unqualified first sentence of F3's proposal does not always hold.
   - **Changed text:** `claudeengine/doc.go`, "A leftover entry of a confined session that ended blocks no resume. It matches no process, or one in a later namespace of the same number, whose start time differs from `procStart`."
   - **Concrete case:** a leftover entry has no `procStart`, and a later namespace reuses the inode and holds a process with that pid. `liveHolder` returns held and unproven, so `checkResumable` refuses the resume. The same happens when the start time cannot be read.
   - **Evidence:** the `liveHolder` comment says "An unreadable start time, or an entry with no procStart, holds unproven", and the review's focus answers say the same of an entry with no `procStart`. I did not establish whether Claude Code ever writes `pidDomain` without `procStart`.

F2's two replacements hold. `prober.go:38` ("names no process or an unrelated one here") is still accurate, because it describes the untranslated pid.

Tool calls:
- One `grep` over `internal/shuttleengine` and `internal/proc` for sibling comments on foreign pids, because my context did not include `prober.go`.
