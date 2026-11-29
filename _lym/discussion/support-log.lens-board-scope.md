```yaml
lens: board-scope
outcome: reported
```

Task: board-scope lens. I checked the decision record against the entry, the board, the peers and the touching notes.

**Findings**

1. LOW. D7 against the entry's "No git checkout is made on Septim". D7 runs `git init` with no commit in the run directory. That is not a checkout, so it stays inside the entry's words. But the entry names "No git checkout" outright, and the record states `git init` without saying why it is not a checkout. Evidence: the entry says "No git checkout is made on Septim", and D7 says "The farm runs `git init` in the run directory and commits nothing". The fix is one clause in D7 saying the repository holds no history or objects of the caller's.

2. LOW. D8 against "Septim runs only the tier's rendered commands". D8 ships the caller's own `lym` binary and runs it on Septim as the farm runner. The entry's "What lym must change" also moves the stray-file check, child cleanup and the guards onto Septim, so lym code must run there. Read that way it is no contradiction, and the record already gives the reason. Evidence: the entry says "Septim runs only the tier's rendered commands; the caller keeps scope, the counter, records, the failure report and the fixer", and in the next bullet "The stray-file check, child cleanup and the CPU, memory and process guards run on Septim".

No BLOCKING or MEDIUM findings, and no `decision`-class finding.

**Goal points of the entry**

- One slot pool across both machines, each with its own count: met (D5, D11).
- A run goes where it should finish first, from tier history plus queue wait: met (D12).
- Every tier may go, `tier0` included: met (D13). `vstest` stays local only because work hubs are deferred, and the entry defers them.
- The worktree is sent with uncommitted edits into tmpfs, the tier runs, go-json streams back, and the tree is deleted: met (D7, D8). On "no checkout", see finding 1.
- The build cache stays in RAM inside WSL2: met (D10). The record also uses no WSL2 disk cache, which the entry allows only after a measurement.
- A down farm means local slots: met (D14).
- The farm server is started by hand from a shortcut and is up exactly while it runs and is connected: met (D2, D3, D16). The record builds no detection of sleep, updates or desktop use, as the entry rules out.
- The server dials out and runs travel over the held connection: met (D2).
- Tests start the server and the caller on one machine: met (the acceptance criteria for D1, D2 and D4).
- Windows holds only `.wslconfig` and the shortcut: met (D16).
- The Slack relay is "if the farm needs it": not needed, and no finding.
- One mode, the hub opts in: met (D5).
- Built first for loomyard from Neve, work hubs later: met. Scope "Out" follows the entry's own deferral.
- Bounds:
  - Closed network: met (D4).
  - The tree is sent from its own machine: met.
  - Nothing leaves WSL2, covering swap, automount, interop, crash dumps, telemetry, network reach and logs: met (D9, D16).
- What lym must change:
  - Only rendered commands run on the farm: met, with finding 2.
  - Guards, the stray-file check and cleanup run on the farm: met (D8).
  - Frames end in a result message, and a missing one gets one local rerun: met (D8, D14).
  - Another Go version, tool floor or protocol version means down: met (D6).
  - The host appears in records and `gate status`: met (D15).
- Open points:
  - Concurrent runs and a night idle: filed as a note (D18).
  - Toolchain provisioning: decided as by hand (Scope), which the entry left open.
  - Employer approval: out of scope.

**Entries, peers and parent commits checked**

- `fabric-core-merge-landing`: touches fabricengine and fabriccore, with no gate code. No conflict.
- `autonomy-refusal-own-tick`, `recorded-llm-session-standin`, `ghrec-first-recording` and `readme-refresh-module-layers`: no gate paths. No conflict.
- Parent commits: `lym loom peers` lists none.
- `gate-runs-at-low-priority` (E12): a local nice level, and the farm design does not touch it. No conflict.
- `go-build-cache-bound` (E4): concerns Neve's cache, and D10 bounds only the farm's RAM cache. No conflict.
- `split-slow-test-packages` (E14): independent. No conflict.
- `gate-runs-retention` (E2): D15 adds fields to records E2 would age out. No conflict.
- `verify-parse-interleaved` (B6): not affected. No conflict.
- `failbatch-test-needs-git` (B4): `lym board get` returned `task: null`, so I could not reach it. D7's `git init` sidesteps the failure on the farm but does not claim to fix the test, so I see no conflict.

**Decision notes**

The board lists no `Decision for remote-gate-farm:` note, and the record has no `Added after Discussion` entries.

**Tool calls**

- `lym loom peers`: my context did not hold the peers or the parent commits.
- `lym board get failbatch-test-needs-git`: my context held only the note's title. It returned `task: null`.
