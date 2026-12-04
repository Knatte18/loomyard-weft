---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/testkit/lymbin/farm_linux.go:201
    summary: subordinateRanges looks the user up in /etc/subgid by the user's gid, but subgid(5) keys each line by login name or UID
    fix: "In subordinateRanges' grant table at internal/testkit/lymbin/farm_linux.go:201, change the subgid row from {subgidPath, &gids, account.Gid} to {subgidPath, &gids, account.Uid}; with both rows now keyed by account.Uid, drop the struct's owner field and pass account.Uid to readSubordinateRange directly."
  - id: F2
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:62
    summary: the change description's blast radius names only lymbin, but the diff also edits the production farm server (farmserve's run-user creation and dpkg status read now take lymdirs constants)
    fix: "In _lym/landing/summary.md, change the line `**Blast radius:** lymbin` to `**Blast radius:** farm`, one word covering the farm server code the diff touches in internal/farmserve and internal/lymdirs as well as the test kit."
  - id: F3
    severity: NIT
    class: consistency
    origin: lens:code-correctness
    location: internal/testkit/lymbin/farm_linux.go:110
    summary: "StartRootFarm's doc says the run user's uid and gid are the highest mapped ids, but runID = min(uids.size, gids.size) is only the highest id mapped in both ranges"
    fix: "At internal/testkit/lymbin/farm_linux.go:110, replace `// The run user's uid and gid are the highest mapped ids.` with `// The run user's uid and gid are the highest id that both the uid and the gid map hold.`"
---

### [LOW] The subgid lookup keys on the gid instead of the user

**Location:** `internal/testkit/lymbin/farm_linux.go:201`
**Issue:** `subordinateRanges` passes `account.Gid` as the id to match in `/etc/subgid`.
The first field of each subgid line is a login name or a UID, never a GID (subgid(5)).
Take a host whose subgid line is keyed by the numeric UID, where uid ≠ gid: the test skips and wrongly says no range is granted.
Take a host where another user's UID equals the test's gid and that user's line comes first: the kit takes that range, and `newgidmap` then fails the test.

### [LOW] The blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md:62`
**Issue:** The `## Merge danger` section gives the blast radius as `lymbin`.
The diff also changes production code in `internal/farmserve`: `ensureRunUser`, `createRunUser` and `Run`'s dpkg default now read constants from `internal/lymdirs`.
A wrong value there would break run-user creation and package provisioning on every root-mode farm, not only the test kit.
The values are unchanged, so the `two-way` door holds, but the one word must cover the farm server.

### [NIT] The StartRootFarm doc overstates which ids the run user gets

**Location:** `internal/testkit/lymbin/farm_linux.go:110`
**Issue:** The run user gets `min(uids.size, gids.size)`.
When the two ranges differ in size, that is not the highest id of the larger range, so "the highest mapped ids" is inaccurate.

## Rejected

- code-affected-set's finding that the widened os/exec exemption does not name lymbin's `/bin/sh` stage. Both rule texts already exempt starting "a built `lymfarm` or its start script" in the namespace. The goal itself calls this shell stage the server's start script ("Its start script puts tmpfs over `/srv`…"), and `StartRootFarm`'s doc does too. The exemption already covers it.
- Commit `4af43f21`'s sentence "The .NET umask 077 test now runs through that server" is outdated by `f5b910ca`. Commit history is no subject for a fix, and no trailer rule covers that sentence.
- The new root-mode test duplicates the body of the non-root umask test. The parent's added decision keeps the non-root test as it is beside the new one, so they cannot be merged.

The focus entries were each driven to a verdict:
- Cleanup leaves no stray process, mount or temp file on any failure path. The deferred writer close gives EOF, and the group kill runs before TempDir removal.
- The mounts stay inside the namespace, because the less privileged mount namespace turns shared mounts into slaves.
- The core-limit skip is keyed on the hard limit itself and names its cause.
- The non-root umask test's assertions are unchanged.
- No stale reference to the moved constants is left, and their values match.
- The PATTERN wording widens the exemption to `newuidmap` and `newgidmap`.
- No trailer is needed.
- The diff leaves `LimitCoreDumps` and the gate prelude untouched.
