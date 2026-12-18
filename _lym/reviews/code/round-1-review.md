---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: decision
    location: docs/research/trial-step3-rerun-cs-sbone.md:108
    summary: The run turned `shuttle.tenting` off on `lyt`, which the Idea leaves on, on an expected refusal that no start on `lyt` showed
    fix: "No text change: the note reports the switch-off truthfully. The run's parent chooses between (a) accepting `lyt` with tenting off until the probe fix, as board note `trial-step3-rer-1b9c97-decisions` already proposes, or (b) having the hub orch or the operator set `shuttle.tenting` to `true` on `lyt` again from its prime worktree."
  - id: F2
    severity: NIT
    class: consistency
    location: docs/research/trial-step3-rerun-cs-sbone.md:48
    summary: The quoted refusal is presented as the message, but it stops after the clause about the approved policy and drops the way-forward clause, with no mark of the cut
    fix: "In the `text` block at docs/research/trial-step3-rerun-cs-sbone.md:48-52, either add the rest of the message as printed, from `; way forward:` on, or end the quote with `…` and add one line after the block that paraphrases the way forward the refusal named. Unverified: the exact printed text, since only the format string at internal/shuttleengine/tenter.go:228 was read and the pane output was not."
  - id: F3
    severity: NIT
    class: consistency
    location: docs/research/trial-step3-rerun-cs-sbone.md:12
    summary: Two sentences are hard-wrapped mid-phrase instead of at sentence or clause boundaries
    fix: "Join `(a one-repository` / `hub), after` at docs/research/trial-step3-rerun-cs-sbone.md:12-13 into one line, and `exists in the tent as a` / `directory of that tmpfs.` at lines 57-58 into one line; both stay under 120 characters, or break at the comma before `after` and before `so` respectively."
---

The diff is docs only: a new study `docs/research/trial-step3-rerun-cs-sbone.md`, its index entry in `docs/research/README.md`, and one added line in the outcome of `docs/research/area-trial-sandboxes-round-3.md`.
The single commit `92d6a7b32` carries no trailers, and none is needed.

Against the Idea:
the note reports one run on each of `cs` and `sbone`, explains why no repeat was made (the refusal is deterministic),
states plainly that the tented drift capture, `dotnet test` and commit were not shown,
and records tenting turned off again on both after the failure.
The one new failure is filed as its own note, `tent-probe-private-home` (board B1, read with `lym board get`).
The first halt, an unapproved policy, is reasonably treated as a missed precondition: the refusal's way forward (`ApproveLine` at internal/tenting/tenting.go:656) names `TENTER_CONFIG_DIR` when the hub sets a config dir, and the bare command came from the operator step, not from lym.

The technical claims hold against the code.
For an existing directory the probe prints `write <i> - <path>` (internal/tenting/writeprobe.go:138-139),
and `writableOf` counts any line whose identity is `-` (internal/tenting/tenting.go:858-859), so an existing private-home directory is counted with no identity comparison.
The policy grants `git-shim-dir` read and exec only (internal/tenting/agentpolicy/grants.yaml:218-221).
`shimRoot` is in `gitWrites` (internal/shuttleengine/tenterreach.go:106), which selects the outdated-policy message at internal/shuttleengine/tenter.go:226-228, and `userStateDir` is among the guarded paths (tenterreach.go:108), as the note says.
No claim of agreement or improvement is made about NuGet, MSBuild or NU1900: the note says those were not reached, which is consistent with the Decided section being untested.

The preamble follows PATTERN-research-preamble: the five fields, `status: open`, and an outcome opening with `open`;
the index entry's outcome opens with `open` and sits under the `platform` section beside the trial it extends.
The round-3 report's preamble gets only an outcome line, and its body is untouched.
The change description matches the diff; `two-way` and `docs` fit a docs-only change.

### [LOW] `lyt` tenting turned off outside the Idea

**Location:** docs/research/trial-step3-rerun-cs-sbone.md:108
**Issue:** The Idea covers `cs` and `sbone` only and states tenting is on in `lyt`. The run turned `lyt` off at 19:57 because the same refusal "was expected there", with no start run on `lyt`. The note reports this honestly, but the action is outside the Idea, and only the parent can ratify it or reverse it.

### [NIT] Quoted refusal cut with no mark

**Location:** docs/research/trial-step3-rerun-cs-sbone.md:48
**Issue:** The format string at internal/shuttleengine/tenter.go:228 goes on with `; way forward: %s` after the quoted text, so the quote is not the whole message, and nothing marks the cut. The way forward is part of what the note calls wrong in the message.

### [NIT] Mid-phrase hard wraps

**Location:** docs/research/trial-step3-rerun-cs-sbone.md:12
**Issue:** Lines 12-13 break inside `a one-repository hub`, and lines 57-58 inside `as a directory`, which is a fixed-column wrap rather than a break at a sentence or clause.
