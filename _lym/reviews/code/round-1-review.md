---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/tenting/writeprobe.go:28
    summary: A check killed between a batch's chmod u+ and chmod u- now leaves owner bits added on every entry of that batch, possibly thousands of loose objects, and neither doc comment says the loss is now batch-wide.
    fix: "In the probeScript doc comment (internal/tenting/writeprobe.go:28-29) and the Confinement.Check doc comment (internal/tenting/tenting.go:721-722), replace the sentence pair ending in \"can leave an owner bit added\" with wording that says a check killed in between can leave the owner bits added on every entry of the batch under test, as on each loose object of a batch beneath a guarded git object store. Leave the script unchanged."
  - id: F2
    severity: NIT
    class: consistency
    origin: handler
    location: internal/tenting/tenting.go:723
    summary: The Check doc says the probe's time grows by one open per read-only loose object, but each such entry also takes two mode changes inside the batch's two chmod runs.
    fix: "In the Confinement.Check doc comment, internal/tenting/tenting.go:723-724, change \"so its time grows by one open, not one process, per read-only loose object of a guarded git object store\" to \"so each read-only loose object of a guarded git object store costs one open and two mode changes within a batch's chmod runs, not a process of its own\"."
---

The diff meets the Expected line of the record's goal.
`find` now sorts the owner-read-only entries into `-perm` groups, and each batch makes one `chmod` call to add the bits and one to restore them.
Per entry, what remains is one open in the batch's shell plus that entry's share of the two `chmod` system calls, with no process of its own.
I compared the moved script with the base text, and it differs only in the walk, `beneath` and the two doc paragraphs the commit names.
No doc elsewhere names the old place or the per-entry behaviour.
The `-perm` groups match the old `ls -ldL` patterns exactly; the code-correctness lens drove that case by case and with hard-linked files.
GNU find runs each `-exec {} +` batch to the end before it walks on, so no `-perm` test sees another batch's temporary mode.
A `chmod` that fails for part of a batch is silent, and it gives the same verdict as the old early `return 1`.
The new count test fails on the old script (4 runs against 49) and passes on the new one.
`TestConfinement_CheckProbesWrites` still builds the same deep paths and asserts what it asserted before.

### [LOW] An interrupted batch leaves its whole batch with owner bits added, and the docs say one bit

**Location:** internal/tenting/writeprobe.go:28
**Issue:** The `walk` adds the bits to every entry of a batch before its tests run and restores them only after the loop (`writeprobe.go:379-383`).
A kill in between, from `runCheck`'s `checkTimeout` or the capture child being ended, can leave the owner write bit added on a whole batch of loose objects, where the old script left at most one entry.
No verdict changes: the next check counts such an entry as writable either way.
Both doc comments still describe the loss as "an owner bit added", which reads as one path.

### [NIT] The Check doc names one open as the whole per-entry cost

**Location:** internal/tenting/tenting.go:723
**Issue:** The new doc sentence says the time grows by one open per read-only loose object.
Each such entry is also changed twice by the batch's `chmod` runs, so the sentence understates the per-entry cost it is there to state.

## Rejected

- No timing figure for a store of thousands of objects: the commit and the summary claim fewer processes, not a time; the count test backs that claim, and the record named the per-entry processes as the cause.
- No verdict test for the `wx` and `x` directory groups beneath a guarded directory: outside tenter, the probe file of a directory beneath is always longer than its parent's, so no positive row can be built at the zero Confinement; the code-correctness lens's run confirmed both the verdicts and the restored modes.
- The count test uses read-only directories rather than files: a file beneath opens after its mode change and stops the walk, and the commit message explains this; the walk it pins is shared by every group.
