---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    location: docs/research/ts-farm-node-dist-send.md:60
    summary: The report says a listener reads its toolchain once as it starts, but the listener rereads the anchor worktree's toolchain at most once a minute and drains when it differs, as the report's own Left behind line shows.
    fix: "In docs/research/ts-farm-node-dist-send.md, section 'What the setup depends on', replace the line \"A listener reads the toolchain once, as it starts, from its own `PATH`.\" with \"A listener reads the toolchain from its own `PATH` as it starts, and again at most once a minute; a read that differs from the version it provisions drains it.\" Keep the rest of the section: a gate call's own `PATH` does not change the listener's, so the hypothetical still holds."
  - id: F2
    severity: LOW
    class: consistency
    location: docs/research/ts-farm-node-dist-send.md:70
    summary: The Left behind line on the drain cites no source and says the listener drained at 15:37:39, while the only record of that time is the moment the listener lost the farm.
    fix: "In docs/research/ts-farm-node-dist-send.md, replace the line \"The listener then resolved the anchor worktree's toolchain to `v22.24.0` and drained itself at 15:37:39, and it ended.\" with \"Once the distribution was removed, the listener's state record names its drain cause: the anchor worktree now resolved its toolchain to `v22.24.0`, not the `v22.23.5` it provisioned. It lost the farm at 15:37:39 and ended.\" Source: the sandbox hub's `_bolt/.lym/farm/listener.json`, fields drain_cause, provisioned and lost.at (14:37:39Z)."
---

### [MEDIUM] The report says the listener reads its toolchain only once

**Location:** docs/research/ts-farm-node-dist-send.md:60

**Issue:** The section 'What the setup depends on' opens with the claim that a listener reads the toolchain once, as it starts, from its own `PATH`.
In `internal/gatecli/farm.go`, the `draining` closure passed to `farmlisten.Run` calls `farmlisten.CallerToolchain` for the anchor worktree again once `anchorToolchainRecheck` (a minute) has passed.
`listenerDrainCause` drains the listener with `farmcore.DrainToolchainMoved` when that read differs from the provisioned version.
The report's own 'Left behind' line records that drain happening.
The hypothetical that follows still holds, since a gate call's `PATH` does not reach the running listener's, but its premise as written is false and contradicts the report itself.

### [LOW] The drain line in Left behind cites no source and misnames the time

**Location:** docs/research/ts-farm-node-dist-send.md:70

**Issue:** Commit 2a2d5b606 added the line that the listener resolved the anchor worktree's toolchain to `v22.24.0` and drained itself at 15:37:39.
The report quotes no line for it, unlike the send section.
The sandbox hub's listener state record bears out the cause: `drain_cause` reads that the anchor worktree now resolves its typescript toolchain to v22.24.0, not to the "v22.23.5" the listener provisions, and `provisioned` lists `v22.23.5`.
The record's 14:37:39Z (15:37:39 local) is `lost.at`, when the farm connection ended, and not the start of the drain.
The record's `listener.log` holds only start lines, so the record is the claim's one source.
The report should name it and give the time as the time the farm was lost.

## Focus verdicts

- Trial location of the unpack and of the call: the Trial asks for the tarball under the task worktree's `.scratch/` and for the call to run from the writer's pane in the task worktree.
  The vitest tier is configured only in the sandbox hub (`_bolt/_lym/config/gate.yaml`, `tier0`), and this repository has no such tier, so the call could only run from a sandbox worktree.
  The change description gives this reason, and says the unpacked distribution stayed in this worktree's scratch directory; this worktree's `.scratch/` is now empty, as the report says.
  The report's wording, "a scratch directory" and "the hub's prime", is accurate and names no tooling.
  Not a defect.
- doc.go attributions: `internal/farmlisten/doc.go` says each run the listener relays asks for the provisioned toolchain, and that a run naming another version the farm's Hello does not report is refused and its call runs the tier on its own machine.
  The report attributes both to doc.go and marks the second as read and not run.
  The provisioned version is also borne out by the state record's `provisioned: v22.23.5`.
  Not a defect, apart from F1.
- Left behind: the claim is backed and consistent with the drain code, but not with the report's "reads once" line; see F1 and F2.
- Gate command: the sandbox's `tier0` is "the vitest suite" (`npx vitest run`); `--tier 0` and the result line's `tier0` agree, as do the 9 discovered and 9 passed with the summary.
- README and old study: the new entry is in the `- [name](path)` shape with an `open` outcome; the old entry's outcome opens with none of the status words, and its preamble is `acted-on` with an outcome naming the slug, as the README and `PATTERN-research-preamble` ask.
  The "Outcome: open" line now sits under the new entry.
  Only the old report's preamble changed.
- Commit messages: the repository's trailer rules cover PATTERN departures, loosened checks and root causes; none applies to a docs-only report, and the Trial's location departure is a forced one the change description states.
  Not a defect.

## Rejected

- The Hello's listing of `v22.24.0` carries no quoted line; the send line follows only when the Hello lacks the version, so the claim is consistent with the quoted log.
- Merge danger `two-way` with blast radius `docs`: the diff changes only research docs, and no record format, config meaning or data.
