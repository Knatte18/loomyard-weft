---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/tenter.go#checkStart
    summary: Under the shipped policy every tented start is still refused, now by the generic write refusal on ~/.local/state/lym, since the walk beneath that guarded directory finds the host account directory bound at claude-tent/<n>
    fix: "The Goal asks that a fix cover ~/.local/state/lym and what the walk beneath it finds, so a start under the shipped policy must pass the check. tentGuards guards userStateDir (internal/shuttleengine/tenterreach.go:108). The shipped policy grants read and write on ${account_dir} (internal/tenting/agentpolicy/grants.yaml:130), and the account directory lies at claude-tent/<n> under that state directory (internal/shuttleengine/claudeengine/doc.go:142). The walk therefore prints host identities for it, and checkStart refuses at its `len(writable) > 0` branch. Proposed change: make the probe's walk beneath a guarded directory skip the start's own account directory, confinement.Values[tenting.PlaceholderAccountDir], which the policy grants for writing on purpose. For example, Check or the probe could take a list of granted write directories that find prunes (`-path <dir> -prune`), with checkStart passing the account directory. Then change TestAgentPolicy_ATaskSessionReadsTheHubAndWritesNoOtherWorktree in internal/tenting/agentpolicy_hub_linux_test.go to want only ownPath written, and fix its doc comment, which says the state directory counts. The alternative is to move the account directory out from under the guarded state directory; choose one. Unverified: that no other write grant of the policy lands beneath the state directory. I read the policy's write grants, and ${lym_temp}'s location was not established. Also unverified: that the changed test fails once the prune is removed."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/tenting/writeprobe.go#probeScript
    summary: In the walk, a stat that fails for one entry of a batch prints the `-` identity for every entry in the batch, so private-home entries count too; a path holding a newline is also split by IFS=$nl into fragment lines
    fix: "In the walk string of probeScript, stop joining found entries with newlines. Keep them as positional parameters: before the test loop set n=$#, and in `for e do`, append each writable entry with `set -- \"$@\" \"$e\"` and drop the tested one with `shift` until n reaches 0, so \"$@\" holds only the writable entries. Then choose stat's flavour once instead of falling back on failure: `if stat -c %d / >/dev/null 2>&1; then fmt=-c; spec='%d:%i %n'; else fmt=-f; spec='%d:%i %N'; fi`. Run `stat $fmt \"write $i $spec\" \"$@\" 2>/dev/null`, and only when it exits non-zero, rerun per entry: `for e do stat $fmt \"write $i $spec\" \"$e\" 2>/dev/null || printf 'write %s - %s\\n' \"$i\" \"$e\"; done`. Drop the `set -f` and the `IFS=$nl`, which then have no use. Unverified: the dash behaviour of `set --` inside `for e do`; POSIX expands the for list once, before the loop."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: The change description says a start that passes pays nothing more because its guarded directories are unwritable, but a passing start now walks writable private guarded directories such as the git shim root, which before ended at the opens test; its end-to-end check by hand would also meet F1's refusal
    fix: "In _lym/landing/summary.md under ## Design decisions, replace the sentence beginning \"A start that passes pays nothing more\" with: \"A start that passes now also walks each guarded directory of its private home or /tmp that it can write, such as the git shim root; those hold few entries.\" Under ## To check by hand, keep the end-to-end tented start, and state it only once F1 is fixed."
  - id: F4
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/tenter.go:190
    summary: checkStart's doc says the git-write refusal names the shipped agent policy and its approval as the way forward, but omits the report through lym selfreport create that the message and doc.go now name
    fix: "In internal/shuttleengine/tenter.go, extend the checkStart doc line \"A guard's git write the tent could write names the shipped agent policy and its approval as the way forward.\" to: \"A guard's git write the tent could write names the shipped agent policy and its approval as the way forward, and a report of the error where the approved policy already is the shipped one.\""
---

### [BLOCKING] Tented starts are still refused, on the state directory

**Location:** `internal/shuttleengine/tenter.go#checkStart`, reached through `internal/shuttleengine/tenterreach.go:108` and `internal/tenting/writeprobe.go`'s `beneath`.

**Issue:** The Goal reports that every tented start is refused.
It says `~/.local/state/lym` is guarded and writable in the tent the same way as the git shim root, "so a fix must cover every existing guarded directory and what the walk beneath it finds".
The diff now compares identities, so the shim root is no longer counted.
The state directory still is:

- `tentGuards` guards `userStateDir`.
- The shipped policy's `account` grant makes `${account_dir}` writable.
- That directory is `claude-tent/<n>` under the same state directory.
- The walk beneath reaches the bound host directory, whose identities match the host's.

`checkStart` therefore skips the git-write refusal and refuses at the generic "write or redirect" one.
The diff's own test pins this: `want := []string{stateDir, ownPath}`, with a comment that the state directory counts because it holds the account directory's write grant.
The trial report and the Goal both predicted this second refusal, and the change description's end-to-end check by hand was not run.

### [LOW] A partial stat failure counts the whole batch

**Location:** `internal/tenting/writeprobe.go#probeScript`, the `walk` string's last two lines.

**Issue:** I ran the stat chain in `.scratch` with one existing and one missing entry.
GNU `stat -c` printed the good line and exited 1.
`stat -f` then ran in GNU's file-system mode, taking the format string as a file name; it printed file-system blocks that `writableOf` ignores, and also failed.
The `for` fallback then printed `write 3 - <path>` for both entries, so the good entry got a real identity line and a `-` line, and `-` counts.
The code-correctness lens showed a path holding a newline is split by `IFS=$nl` into fragments that fail stat the same way.
Both cases fail closed: a false refusal, never a missed write.
They are rare inside a fresh start.

### [LOW] The change description's cost claim and its check by hand

**Location:** `_lym/landing/summary.md`

**Issue:** "A start that passes pays nothing more, since its guarded directories are unwritable and were walked in full before too."
A passing start's guarded directories include writable private ones: the git shim root, which the new test probes, and a private `/tmp` path.
Before the diff, `opens` succeeded on those and skipped the walk; now `beneath` runs on every existing directory.
"Starting a tented session … confirms the fix end to end" would meet F1's refusal.

### [NIT] checkStart's doc omits the new report clause

**Location:** `internal/shuttleengine/tenter.go:190`

**Issue:** The git-write refusal and `doc.go` now name a report through `lym selfreport create` where the approved policy already is the shipped one.
The function's own doc names only the policy and its approval.

## Rejected

- Missing-path branch's exit-status change (`writeprobe.go`, lens:code-scope, LOW scope): the line rewrite is correct, as the correctness lens confirmed. It changes no outcome production reaches, since read paths always follow the write paths. A revert would only reinstate a latent false refusal, so flagging it is over-flagging.
- `OutdatedAgentPolicyWayForward`'s doc still says "older" (`tenting.go:676`, lens:code-affected-set, NIT): the doc describes the copy-and-approve text that symbol returns. That text fits a differing policy equally, its other callers are about outdated policies, and the diff does not touch the symbol.
- `docs/research` outcome lines claiming the probe "counts no write that lands in tenter's private home" (handler check): this describes the code, which the diff bears out, not a measured figure. Both lines also say step 3 is still owed.
