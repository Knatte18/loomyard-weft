---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/role-beams.md:22
    summary: "The orch role and README.md:104 say a set in the beam's worktree changes the start value, but a task forked from the beam holds its own copy of off, so the set misses every task already started, and a grouping project's run_settings inside the beam lose to that copy."
    fix: "In contracts/orchrole/role-beams.md, after the line \"once its Beam-Up row is done: a value set before that is overwritten.\", add these lines: \"The new value reaches only tasks started after it, since a task's worktree forks the beam's `beam.yaml`.\" / \"For a task already running, run the same command in that task's worktree.\" / \"A `beam.pull_request` in the `run_settings` of a grouping project under the beam loses to that forked value too, so set it in the task's own `run_settings` before the task starts.\" In README.md, extend the sentence that ends \"in the beam's worktree changes it.\" to end \"in the beam's worktree changes it for the tasks started after that.\" Change no code: exempting the key from a task's own files in internal/dobbyengine/tasksetting.go would also ignore a value set by hand in a task's worktree. Unverified: that a task's own run_settings reach its local config file rests on docs/overview.md:692, not on a read of the Seed-Child code."
  - id: F2
    severity: NIT
    class: consistency
    origin: handler
    location: internal/loomcli/pawlwiring.go:272
    summary: "The rewritten docstring of writeNewBeamSettings runs 13 lines, past the 10-line limit of scribe:code-quality, and holds reasons and what the later mark does, which that skill keeps out of a docstring."
    fix: "Replace the docstring with: \"// writeNewBeamSettings gives a new beam's tracked beam.yaml the settings a beam starts with, and commits the file.\" / \"// It sets beam.pull_request to off and removes beam.account and beam.task_account, whatever values the file forked with.\" / \"// It acts on the beam slug at location only while the pair is not yet marked a beam;\" / \"// a marked pair, or one with no origin record, is left as it is.\" / \"// A value set in the unmarked pair is replaced as well.\" / \"// A key the worktree's local file holds is left, and wins over the tracked file.\" Keep the one reason the code cannot show as a comment inside the function, above the line that sets subject: \"// An earlier call may have written the file and failed to commit it, so this commits even when nothing changed.\""
---

The diff makes the change the board entry asks for.
A new beam gets `beam.pull_request: off` in its own `beam.yaml` before its first mark, a marked beam is never touched, and the beam's landing notice leaves the key out.
The tier1 test of the beam closures, `TestRecordsFamily_BeamPairClosuresWriteTheirRecords`, passes on this tree.

### [MEDIUM] The way to change the start value does not say which tasks it reaches

**Location:** `contracts/orchrole/role-beams.md:22`, and the same gap at `README.md:104`

**Issue:** A task's worktree forks its `beam.yaml` from its parent (`pattern/PATTERN-config-layers.md:150`), so each task of a new beam now carries the beam's `off` in its own file.
`lookupWithPlace` in `internal/dobbyengine/tasksetting.go` reads a task's own files first, and `readsOwnFiles` exempts only `beam.window_placement` from that.

Two things follow that the text does not say:

- An operator who sets `review` on the beam still gets landings with no review from every task already started.
  Before this change a new beam whose parent file set no value left those tasks following the chain.
- A plain project inside the beam may set `beam.pull_request` in its `run_settings`.
  The task's forked `off` is read before that place, so the project's value never decides.

The lookup order is older than this diff, but the diff makes every new beam meet it.
The lens rated this LOW.
It is MEDIUM here because the result is a landing without the review the operator asked for, with nothing that tells them.

### [NIT] The docstring of `writeNewBeamSettings` is over the length limit

**Location:** `internal/loomcli/pawlwiring.go:272`

**Issue:** `scribe:code-quality` says to cut every line that says how once a docstring passes 10 lines, and to rewrite a docstring that breaks the rules when its function changes.
This one has 13 lines.
They include why the file is committed when unchanged, why the accounts are dropped, and that the mark refuses a pair with no origin record.

## Focus entries

- **What the write leaves in `beam.yaml`.**
  Not a defect. The worktree layer is sparse in a hub, so only `pull_request` is added and no other key is pinned.
  The file always exists after the write, so the commit holds without the removed guard, and an unchanged file commits nothing and returns no error.
- **Written once, and existing beams.**
  Not a defect. `origin.Beam` guards the write, no production caller found creates a pair already marked, and an adopted pair keeps the mark in its origin record.
  A halt before the mark repeats the write, and a halt after it does not.
- **Where the value takes effect.**
  The beam's own file is the nearest place above a task, for a nested beam too, and a worktree-local file still wins, as the change description says.
  The forked copy in each task is F1.
- **The beam's own landing and its verbs.**
  Not a defect. Under `off`, a recorded pull request is still merged on GitHub, `lym beam pr open` does not read the setting, and GitHub's rules still require one.
  No records merge that could replace the beam's `beam.yaml` was found, by a search of `internal/fabricengine`, `internal/landingshed`, `internal/loomcli` and `internal/beamcli` rather than a driven merge.
  No text was found that still says a new beam waits for a review.
- **The notice.**
  It also hides a value the operator set later, which the answer key asks for: "its config-change notice does not name it".
  The changed rows still check what their names say, and a task's landing still names the key.
- **The descriptions.**
  The claims match the code, apart from F1.
  The trimmed `Long` text lost only the reason a died first pass needs `--anchor` again; the instruction itself stands.

## Rejected

- The `two-way` door in the change description: beams made while the change stood keep `off` after a revert, but the diff changes no record format, no setting's meaning, deletes no data and pushes nothing outward, and one config set undoes the value.
- The trimmed wording in the `lym beam create` help as unrequested scope: the new line needed room under the tested cap on help length that the scope lens found at `cmd/lym/clitree_test.go:169`.
- A missing `Root-Cause:` trailer: the entry is labelled `enhancement` and asks for a new start value, not a bug fix.
