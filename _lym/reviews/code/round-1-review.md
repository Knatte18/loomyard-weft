---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: go.mod:8
    summary: tenter is pinned to the untagged pseudo-version v0.7.1-0.20261215110401-37bce16a5b99, while the record's added entry asks tenter to tag a release and the run to bump to the version the orch mails; the proxy lists no tag past v0.7.0
    fix: "Leave the pin in place and defer to the run's parent, who either confirms that the version the orch mailed is this pseudo-version, so the pin stands, or names the tagged tenter release to bump go.mod and go.sum to. Unverified: the mailed version itself, which no file of the branch records."
---

### [MEDIUM] tenter pin is an untagged pseudo-version, not the mailed release

**Location:** `go.mod:8`

**Issue:** The record's added entry (`_lym/discussion/decision-record.md:19`) says the orch asked tenter's hub to drop the three grants and to "tag a release". It also says "once the orch mails the version, the run bumps tenter in go.mod and go.sum to it".
The diff pins `v0.7.1-0.20261215110401-37bce16a5b99`, and `_lym/landing/summary.md` says that moving to a tagged release "is left to a later change".
`go list -m -versions github.com/Knatte18/tenter` lists nothing past `v0.7.0`.
The pinned commit's `cli/testdata/lym-agent/grants.yaml` matches lym's copy apart from comments, so the parity test holds.
Only the parent can say whether this pin is the version that was mailed.

## Rejected

- In-process `Bolt.Push` inside a tent would now fail to update the remote-tracking refs in the records store. Rejected: a tent has no GitHub write except the host's reset push (`PATTERN-tent-exits`), so such a push failed before this change too.
- Tented writes to other pairs' records worktrees, which the pattern now says the grants refuse. Rejected: those worktrees and their admin dirs were outside every write grant before this change too, since `${hub_dir}` is read-only and `records`/`records-git-dir` name only the own pair. The own pair's and the hub Bolt's commits and pulls go through the broker routes in `internal/fabricengine/tentrecords.go`, which satisfies the Idea's precondition.
- Duplicate entries in `gitWrites` when the worktree and Bolt share one common dir. Rejected: the duplicates are harmless, since the guard's paths are compacted and `gitWrites` is only read through `slices.Contains`.
