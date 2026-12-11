---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/tenting/tenting.go:145
    summary: beneath fails open, since a find that cannot run, or an empty uid from a failed id, yields no output and reads as nothing beneath being writable
    fix: "In probeScript, right after the line `uid=$(id -u)`, add a line that ends the script with a failing status when the walk cannot run, so Check returns an ErrRefused error holding the reason: `[ -n \"$uid\" ] && command -v find >/dev/null || { echo \"tenter probe: find or id cannot run, so what lies beneath a guarded directory cannot be judged\" >&2; exit 1; }`. checkStart in internal/shuttleengine/tenter.go:110-111 already turns such an exit into a refusal whose way forward says to fix what tenter names. Add one sentence to the probeScript doc saying that a walk that cannot run ends the script with a failing status. Left unchanged: find meeting an unreadable subdirectory, which the docs already state is not judged."
  - id: F2
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/tenting/probe_test.go:74
    summary: the walk's opens route beneath a guarded directory, which finds an owned entry whose mode denies the write and must restore that mode, has no test that would catch its break
    fix: "In TestConfinement_CheckProbesWrites, turn the deep-path setup at lines 77-92 into a local closure that takes a leaf name and returns the deep directory and its short file `a`. Call it once for the existing case and once for a second deep directory (say leaf `e`, built under base resolved like the first), whose file `a` is written \"kept\" and then set to 0o444 with permkit.Chmod. Append the second directory to guarded and want. Add its file to the content loop at line 134 and to the mode map at line 129 with 0o444. Unverified: that this row fails when the `-user \"$uid\" ... -exec sh -c \"$walk\" sh \"$nonce\" opens {} +` branch of beneath is broken; check that by hand once."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: handler
    location: docs/research/llm-code-run-unconfined.md:29
    summary: the research docs quote the walk's 0.4 to 0.7 s on a Claude plugin tree without naming its set-up (a copy, outside tenter, the script altered so every write fails), and the commit message offers no sign the timed command took the shipped walk's path
    fix: "In docs/research/llm-code-run-unconfined.md:29 and docs/research/README.md:357, replace the timing clause with one naming the set-up, such as `timed outside tenter on a copy of a Claude account's plugin tree of 8,841 entries, with every write made to fail as under a tent that denies the tree, that walk took 0.4 to 0.7 s against the check's 30 s timeout`. In _lym/landing/summary.md's cost section, name how the timed script differed from the shipped probeScript, and add a sign that it took the shipped walk's path, such as the count of entries routed to opens and to writes, or of sh batches find started."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: _lym/landing/summary.md:41
    summary: the change description says the walk stops at the first writable entry it finds, but the exit at tenting.go:143 ends only the current find -exec batch, and find walks on through the rest of the tree
    fix: "Replace the summary line `The walk stops at the first writable entry it finds.` with `Each batch of the walk stops at its first writable entry; find still walks the rest of the tree.`"
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/tenting/tenting.go:105
    summary: the docs say a mode the probe changes is restored at once, but the walk now runs opens on owned entries at any depth, and a check killed at checkTimeout between opens' two chmods leaves that entry's owner bits widened
    fix: "Replace `A mode it changes is restored at once.` in the probeScript doc (tenting.go:105) and the Check doc (tenting.go:564) with `A mode it changes is restored once its test ends, so a check killed in between can leave an owner bit added.`"
  - id: F6
    severity: LOW
    class: design
    origin: handler
    location: internal/tenting/probe_test.go:74
    summary: the deep-path row assumes Linux's PATH_MAX of 4096, yet the test file builds on every OS but Windows, so on macOS (PATH_MAX 1024) MkdirAll fails and the test stops at Fatalf
    fix: "Move the deep-path setup (probe_test.go:74-92) into the existing `if runtime.GOOS == \"linux\"` block at line 93, and make the deepFile content check at line 134 run only when that block ran, for example by appending deepFile to the checked list inside that block. PATTERN-test-speed's No test skips by design asks that a row bound to one OS is not generated on another."
---

### [MEDIUM] The walk beneath fails open when find or id cannot run

**Location:** `internal/tenting/tenting.go:145`
**Issue:** `beneath` runs `find` with its stderr sent to `/dev/null` and treats empty output as "nothing writable beneath".
With `find` off the tent's PATH, or exec of it denied, or with `id -u` failing so that `-user ""` makes find refuse its expression, the output is empty and every guarded directory passes.
The correctness fork ran the shipped script on a writable tree with a PATH that lacked `find` and got no report.
I confirmed that an empty `-user` makes this machine's find refuse the expression.
That reopens the gap the task closes, without any error.
Elsewhere the script fails closed: `readlink` failing ends it at `tenting.go:169`.

### [MEDIUM] The opens route beneath a guarded directory is untested

**Location:** `internal/tenting/probe_test.go:74`
**Issue:** The test's one case beneath a directory is a 0o644 file, which find routes to `writes`.
The other branch, the `-user "$uid" ... opens` route, is a separate find expression.
It decides every owned entry whose mode denies the write, such as a 0o444 git object in a plugin marketplace's `.git` or a 0o555 hook, and it is the only place the walk changes modes.
If that branch broke, the probe would miss a grant reaching such an entry, letting a session write code lym runs outside the tent, and nothing would fail.
The correctness fork showed that a 0o444 owned file beneath a long-path directory is found and keeps its mode, so the row is cheap to add.
A writable subdirectory beneath, and a link beneath, cannot be reached outside a tent with the long-path trick, since any path beneath is longer still. I raise neither.

### [MEDIUM] The timing figure in the docs omits its set-up and shows no sign it took the shipped path

**Location:** `docs/research/llm-code-run-unconfined.md:29`
**Issue:** The goal asks for the walk to be timed on a real account's plugin tree cache before it lands.
The commit message and the summary say the time came from a copy of the tree, with the timed script altered so that every write fails.
The research docs state "on a Claude plugin tree of 8,841 entries that walk took 0.4 to 0.7 s" with none of that set-up.
Neither the commit message nor the summary shows that the altered script routed entries as the shipped one does, such as a count of entries sent to `opens` against `writes`.
On this machine `~/.claude/plugins` holds 8,841 inodes, and 9 owned entries deny their owner the write, which matches the summary.
Those 9 lie in the packed git repositories under `marketplaces/`.
Loose objects left by a fetch are owner-read-only too, and each costs the forks of `opens`.
So the figure depends on the tree's state, which makes naming the set-up matter.

### [LOW] The change description says the walk stops at the first writable entry

**Location:** `_lym/landing/summary.md:41`
**Issue:** `{ echo found; exit; }` at `tenting.go:143` ends one `sh -c` batch only.
`find` has no `-quit` there, so it keeps walking and starts a batch per chunk of arguments until the tree ends.
The result stays correct, since any "found" line makes the output non-empty, but the description claims an early stop the code does not make.

### [LOW] "A mode it changes is restored at once" no longer covers a killed walk

**Location:** `internal/tenting/tenting.go:105`
**Issue:** `opens` adds an owner bit, tests, and removes it.
The walk now does this for every owned, mode-denied entry at any depth.
The summary's own worst case, 124 to 145 s against a 30 s timeout, spends most of its time in those pairs, so a kill between them is likely there.
The bit added is the owner's own write or search bit, so the harm is small, but the doc's promise is unconditional.

### [LOW] The deep-path row breaks the test on macOS

**Location:** `internal/tenting/probe_test.go:74`
**Issue:** The file's build constraint is `!windows`, and it already keeps its one Linux-only row under `runtime.GOOS == "linux"`.
The new row builds a path of 4,060 or more characters unconditionally.
On macOS, whose PATH_MAX is 1024, `os.MkdirAll` fails and `t.Fatalf` stops the whole test.
No gate in this repository runs macOS, so this is LOW.

## Rejected

- The correctness fork's claim that the walk can outlive `Check` and change modes after the probe lock is released: the probeScript doc states that each check runs in its own PID namespace, whose processes end with it, and the fork showed no run where a walk survived; the remaining part of that finding is kept as F5 at LOW.
- The correctness fork's severity of MEDIUM for the restore claim: the mode left behind only adds the owner's own bit, which the owner could set anyway outside a tent, so it is LOW.

Focus verdicts not raised as findings:
- `writes()` brace group with `set -C`: under dash, `bash --posix` and busybox sh, a failed redirect on `true` leaves the shell running with noclobber off, directly and in the eval'd copy; not a defect.
- find grouping: `-a` binds tighter than `-o` and `-exec ... +` is true, so each entry takes exactly one of `opens` and `writes`; the `-perm -300` and `-perm -200` filters match `opens`' case arms; a later batch's unprinted result is harmless, since one "found" line suffices; not a defect.
- Whether the plugin tree is the largest guarded directory: on this machine lym's install directory is `~/go/bin`, and the hooks and Bolt config directories are small; the plugin tree is the largest here.
- The probeScript doc's "every other entry costs one open in the shell and no new process" holds per entry; find's `sh -c` batches are shared across entries.

## Focus departures

- Directive: "internal/shuttleengine/tenter.go error text: the remedy tells the user to list each reported path under read_only. When the grant is on a subdirectory or file beneath the reported path, does listing the parent under read_only actually override a more specific write grant in tenter's policy, or does the way-forward advice now lead nowhere?" Not settled: no `tenter` is installed on this machine, and the repository holds no statement of how tenter ranks a `read_only` entry against a more specific write grant. The message's other step, to narrow the grant that reaches the path, still holds whatever that ranking is. I judged that naming the guarded parent together with "or a file or directory beneath" is enough to act on, and raised no finding.
