---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    location: docs/research/platform/landlock-trials-2026-12.md:127
    summary: The report says the detach-client -E command runs in the attach client's domain, but no check in tmux-domain's runReport tells the client's domain from the server's; every check it makes gives the same result in both.
    fix: "In docs/research/platform/landlock-trials-2026-12.md, change line 127 to say what was measured: '`detach-client -E` replaces that client with a command that runs under a Landlock restriction.' Change line 133 to 'A command an agent sends through `detach-client -E` stays restricted; which of the two domains it runs in is not measured.' In the table at line 250, change the last cell to 'yes; the -E command runs restricted, its domain unmeasured'. In _lym/landing/summary.md line 35, change 'runs under the attach client's restriction' to 'runs restricted'. Leave the code and data as they are, since a new check would need a fresh run on Neve from a shell outside tmux."
  - id: F2
    severity: MEDIUM
    class: design
    location: docs/research/platform/landlock-trials-2026-12.md:257
    summary: "The row 'The area's ruleset fails loud on a missing path at start (D3) | 7 | yes' rests on the trial's own newRuleset helper failing its O_PATH open, not on the area's ruleset builder; the trials themselves skip missing paths (appendIfPresent, os.Stat over systemDirs), so the check does not test the property the row claims."
    fix: "In docs/research/platform/landlock-trials-2026-12.md line 257, change the row to '| A rule on a missing path cannot reach Landlock: its O_PATH open fails with ENOENT first (D3) | 7 | yes; whether the area fails loud or skips the path depends on its ruleset builder, which no trial runs |'."
  - id: F3
    severity: LOW
    class: consistency
    location: docs/research/platform/landlock-trials-2026-12.md:26
    summary: "The claim that both runs agree line for line bar pids, thread counts, temporary paths and commit hashes leaves out the times that differ: tmux-domain's 'created Sat Dec  5 12:02:14' against '12:02:22'. The summary's shorter list, 'bar pids and paths', also leaves out thread counts and commit hashes."
    fix: "In docs/research/platform/landlock-trials-2026-12.md line 26, change the list to 'bar pids, thread counts, temporary paths, commit hashes and times.' In _lym/landing/summary.md line 27, change 'bar pids and paths' to 'bar pids, thread counts, paths, commit hashes and times'."
  - id: F4
    severity: LOW
    class: consistency
    location: _lym/landing/summary.md:7
    summary: "The summary says 'No lym code changes' and the report says 'no lym code changed', yet the diff edits two lym test files, internal/lymcwd/enforcement_test.go and internal/fslink/linkcalls_enforcement_test.go."
    fix: "In _lym/landing/summary.md line 7, change 'No lym code changes.' to 'No lym production code changes; two scan allowlists in lym's tests admit the trials' directory.' In docs/research/platform/landlock-trials-2026-12.md line 17, change 'and no lym code changed' to 'and no lym production code changed'."
  - id: F5
    severity: LOW
    class: consistency
    location: docs/research/platform/landlock-trials/run.sh:18
    summary: "The header says run.sh builds from the repository it lies in, but root comes from git rev-parse --show-toplevel of the current directory, so a run from outside the repository fails and a run from another checkout builds and writes data there."
    fix: "In docs/research/platform/landlock-trials/run.sh, replace lines 18-19 with: here=$(cd \"$(dirname \"$0\")\" && pwd) then root=$(git -C \"$here\" rev-parse --show-toplevel), keeping data=\"$here/data\" on the next line."
  - id: F6
    severity: LOW
    class: consistency
    location: docs/research/platform/landlock-trials-2026-12.md:151
    summary: The report says go and git need no grant beyond the system directories, ~/.gitconfig, ~/.config/git, the hub and its caches, but the trial's ruleset also granted reads on /proc, /sys, /dev and /run and access to /dev/null, /dev/pts and /dev/ptmx, and the trial cannot tell which of those the tools needed.
    fix: "In docs/research/platform/landlock-trials-2026-12.md line 151, change the sentence to '`go` and `git` need no grant beyond the trial's allow list: the system directories, reads on /proc, /sys, /dev and /run, the device grants, `~/.gitconfig`, `~/.config/git`, the hub and its caches.'"
  - id: F7
    severity: LOW
    class: consistency
    location: docs/research/platform/landlock-trials-2026-12.md:231
    summary: "The report says ABI 11 accepts no filesystem right above bit 16 and no scope above bit 1, but the trial tried only filesystem bits 17 to 23 and 63, and scope bits 2 to 5."
    fix: "In docs/research/platform/landlock-trials-2026-12.md line 231, change the sentence to 'ABI 11 refuses filesystem bits 17 to 23 and 63, and scope bits 2 to 5, the bits the trial tried.' Change line 232 to 'So no filesystem right this kernel accepts among those tried lies outside the ABI 9 set the area handles.'"
  - id: NIT1
    severity: NIT
    class: consistency
    location: docs/research/README.md:313
    summary: The index entry's link text 'seven standalone programs' points at run.sh, not at the programs' directory.
    fix: "In docs/research/README.md line 313, change the link target from platform/landlock-trials/run.sh to platform/landlock-trials/."
---

The diff adds seven standalone `//go:build ignore` trial programs, a run script, 16 recorded runs and a report, and adds a directory key to each of two scan allowlists.
I read every piece of the diff whole, the decision record, the change description, `PATTERN-research-preamble` and `internal/testkit/scankit/scankit.go`'s `Allowlist`.
I ran `lym gate test ./internal/lymcwd ./internal/fslink`: 170 passed, 0 failed, 4 skipped.
The programs answer the Idea's seven questions, and the recorded data matches the report's tables.
Both runs used the code at HEAD: no commit after `c9117a12a` touches a `main.go`.
No finding blocks.

### [MEDIUM] The detach -E command's domain is claimed but not measured

**Location:** docs/research/platform/landlock-trials-2026-12.md:127

**Issue:** `runReport` in `tmux-domain/main.go` checks NoNewPrivs, a write beside the working directory, a connect to the server's socket and a connect to the session bus.
In the server's domain and in the granted client's domain, each of those checks gives the same result: both domains carry NoNewPrivs 1, both may write only under the working directory, the server's domain needs no grant for its own socket and the client's domain holds one, and both are refused the bus.
So the data shows that the command runs restricted, not that it runs in the client's domain.
A signal 0 to the server's pid would tell the two domains apart, since the scope refuses it only across a domain's edge.

### [MEDIUM] The "fails loud on a missing path" row tests the trial's helper, not the area

**Location:** docs/research/platform/landlock-trials-2026-12.md:257

**Issue:** `rule-on-missing-path` calls the trial's own `newRuleset`, whose `unix.Open` with `O_PATH` returns ENOENT.
Landlock cannot see a path that cannot be opened, so the case shows only that an open fails.
Whether the area fails loud depends on how its ruleset builder treats that error.
The trials' own builders skip a missing path through `appendIfPresent` and the `os.Stat` loops over `systemDirs`.
A "yes" in the design table therefore states a result about the area that no trial measured.

### [LOW] The list of what differs between runs is incomplete

**Location:** docs/research/platform/landlock-trials-2026-12.md:26

**Issue:** `tmux-domain-run1.txt` and `-run2.txt` differ in the session's creation time, which neither the report's list nor the summary's names.
The summary's list also leaves out thread counts, which differ in `threads-seccomp`, and the commit hashes in `toolchain`.

### [LOW] "No lym code changes" while two lym test files change

**Location:** _lym/landing/summary.md:7

**Issue:** The two allowlist edits are lym test code.
On scope, I judge them licensed by the cap: the Idea puts the programs under `docs/research/platform/landlock-trials/`, the programs call `os.Getwd` and `os.Symlink` there, and without the entries both repository scans fail.
They change no lym behaviour.
The wording should say so, not deny the edits.

### [LOW] run.sh resolves the repository from the current directory, not from where it lies

**Location:** docs/research/platform/landlock-trials/run.sh:18

**Issue:** The header says "It builds from the repository it lies in", and the usage line runs it from the repository's root, where the two agree.
From any other directory, `git rev-parse --show-toplevel` answers that directory's repository or fails.

### [LOW] The toolchain section's grant list is shorter than the ruleset it ran under

**Location:** docs/research/platform/landlock-trials-2026-12.md:151

**Issue:** `runDomain` in `toolchain/main.go` also grants `systemReadDirs` and the three device rules.
The trial cannot show that `go` and `git` needed none of them.
So "need no grant beyond" a shorter list says more than the trial measured.

### [LOW] The ABI 11 bit claim is wider than the bits tried

**Location:** docs/research/platform/landlock-trials-2026-12.md:231

**Issue:** `rights-beyond-abi-9` loops over filesystem bits 17 to 23 and scope bits 2 to 5, then tries bit 63.
Bits 24 to 62 and scope bits above 5 were not tried.

### [NIT] Index link text names the programs but points at the script

**Location:** docs/research/README.md:313

**Issue:** The link text says "seven standalone programs" while the link opens `run.sh`.

## Rejected

- Allowlist keys (focus 1): `scankit.Allowlist.Allowed` matches a key ending in `/` as a path prefix, and `internal/lymcwd/` already uses that form.
  The fslink scan's key `<path>:os.Symlink` and the cwd scan's file path both fall under `docs/research/platform/landlock-trials/`.
  The gate run passes, and with it each scan's stale-entry check, so both new keys match files.
- DIFFERS lines (focus 2): the `socket-grants` pair comes from the grandchild's rule on `/` granting rights its ruleset does not handle.
  The kernel refuses that rule with EINVAL, as the `right-not-handled` case shows, so the nested domain was never made, as the report says.
  No row the report marks as holding rests on that nesting: the outer-domain socket row is marked unmeasured.
  The `threads-seccomp` line comes from `exec.Cmd.Run` opening `/dev/null` for writing when no output is set.
  `Output` captures stdout and stderr and opens `/dev/null` for reading only, so the report's explanation matches `os/exec`.
- Logic of the rulesets (focus 3): every program checks `landlock_add_rule` and `landlock_restrict_self`, and the `inheritance` nesting check runs after a confirmed nested restriction.
  The unchecked errors in `failure-modes`' set-up cases, such as `createRuleset` and `unix.Open` before `addRuleFD`, feed a call whose expected errno would differ if they failed, so a silent fault would show as DIFFERS.
- run.sh constraints (focus 4): it refuses when `TMUX` is set, gives each run its own `mktemp` directory under `/tmp`, runs each binary twice and removes each directory.
  Only the trials' own children restrict themselves.
- Cap (focus 5): one machine, seven programs, `threads-seccomp` built with cgo off and on, two runs each; no lym or hub process is restricted.
- Tooling names (focus 6): the report's `by` field follows the index's existing `<slug>, darn writer on <model>` convention, which the preamble test owns.
  The added documents name no board, Sketch or decision record.
  `lym` appears only as the repository's own subject.
- Merge danger (focus 7): `two-way` and `docs` hold.
  The diff adds research files and two test allowlist rows, changes no record format, config meaning or data, and pushes nothing.
