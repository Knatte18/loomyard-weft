```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. For each function and branch the diff adds or changes, I ran one concrete case through the code.

**Functions and branches, with the case run**

- `tentGuards`, the shim root and host-git root resolution: `UserStateDir` fails → error that names the root. Correct.
- `tentGuards`, the linked worktree at `worktreeRoot`: the common dir's `objects`, `refs` and `logs` are added to `gitWrites` and `paths`. Correct.
- `tentGuards`, a prime with a `.git` directory: `readCommonDir` returns the git dir, so `GitDir == CommonDir`, `primeGitDir` is set and nothing is added. Correct.
- `tentGuards`, a `worktreeRoot` with no `.git` of its own (for example a subdirectory root): `dotgit.Read` returns `ErrNotRepository`, so there is no prime and no store probe. The record does not settle this; see F5.
- `tentGuards`, Bolt as a checkout other than the root: only `dir == worktreeRoot` adds git writes. Correct.
- `tentGuards`, the `logs` directory missing: the probe judges the nearest existing directory, the common dir, which has a read-only grant, so `logs` is not writable. Correct.
- `checkStart`, the prime with landlock enforced and the check passing: refused with the prime message. Correct in isolation, but it is reached only after tenter's check start; see F3.
- `checkStart`, the prime when `check` returns `ErrRefused`: `refusedStart` returns first and names `lym tenter approve`. Wrong way forward for a prime; see F3.
- `checkStart`, landlock not enforced with only refs reported writable: the refs are lifted and the start goes on. Correct.
- `checkStart`, landlock not enforced with the shim root reported: the root is lifted, but `userStateDir` above it is also reported and is not lifted. Wrong; see F2.
- `checkStart`, landlock enforced, the shipped HEAD policy and a linked worktree: refs, objects and logs are reported writable, so the start is refused. Wrong; see F1.
- `checkStart`, `gitWritable` together with other writable paths: only the git message is shown; the other paths surface on the next start. Acceptable.
- `codeRunConfinement`, setting `primeGitDir` to empty: inside a tent the guard is already empty, so this is harmless. Correct.
- `HostGitConfigRoot` and `HostGitConfigDir`: the error on a state-dir failure is now worded at the root, not the directory. Fine.
- `LandlockMissing`: `"landlock (the kernel lacks Landlock)"` parses to `landlock`, which matches tenter's `LayerLandlock = "landlock"` in `internal/approval/report.go:16`. Correct. An empty `NotEnforced` gives false. Correct.
- `OutdatedAgentPolicyWayForward`: with `ConfigDir` set it is correct; with `ConfigDir` empty the text is contradictory; see F4.
- Test helpers `linkedCheckout` and `primeCheckout`: `commondir` `../..` from `common/worktrees/wt` resolves to `common`. Correct.

**Findings**

- **F1 — BLOCKING, design.** Location: `internal/shuttleengine/tenter.go` `checkStart` (the `gitWritable` branch); `internal/tenting/tenting.go` `OutdatedAgentPolicyWayForward`.
  At HEAD the shipped `internal/tenting/agentpolicy/grants.yaml` still grants `git-objects`, `git-refs` and `git-logs` `[read, write]` (the grants block under `# A linked worktree commits with writes…`). So, with landlock enforced, every tented launch, revival and code run in a linked worktree is refused.
  The refusal says "the approved policy is older than the shipped agent policy, which grants no such write". That is false at HEAD. Its way forward, copying the shipped policy, leaves the refusal in place.
  Evidence: `grants.yaml` `git-refs` grant; the `checkStart` message text in the diff piece `002`, hunk at `tenter.go:197`.

- **F2 — MEDIUM, design.** Location: `internal/shuttleengine/tenter.go` `checkStart` (the `!enforced` filter); `internal/shuttleengine/tenterreach.go` `tentGuards`.
  The shim root and the host-git policy root both lie under `userStateDir`, which `tentGuards` always probes. `Confinement.Check` counts a directory writable when anything at any depth beneath it is (doc comment at `tenting.go`, `Check`).
  So any report that names either root names `userStateDir` too. The lift removes only exact `gitWrites` entries, so the start is still refused, now by the generic "list under read_only" message. Without landlock, D9's not-enforced carve-out therefore never applies to these two probes.
  `TestTentReach`'s not-enforced row fakes a report holding only the refs path, so it does not exercise this.
  Evidence: `tenterreach.go` `paths := append(..., userStateDir)`; `tenter.go` `slices.DeleteFunc(writable, … guard.gitWrites …)`.

- **F3 — MEDIUM, design.** Location: `internal/shuttleengine/tenter.go` `checkStart`; the prime check comes after `check(...)`.
  The prime refusal runs only after tenter's check start has run. Before that, `tentConfinement` has already created the hub directories and resolved the session's shim `PATH`.
  If tenter refuses the start (config not approved, or a layer missing since approval), `refusedStart` returns first and names `lym tenter approve`. Approving clears nothing for a prime: the next start hits the prime refusal.
  If tenter cannot be started, the prime gets "make the lym binary runnable". D9 asks for the refusal before tenter starts, on any layers.
  Evidence: `checkStart` order: `check`, then `ErrRefused` → `refusedStart`, then `primeGitDir`.

- **F4 — LOW, design.** Location: `internal/tenting/tenting.go` `OutdatedAgentPolicyWayForward`.
  With `ConfigDir` empty (a start with no Bolt), the text reads "to the hub's _tenter/grants.yaml, the grants.yaml tenter finds from the start's worktree". It names a hub directory that such a start does not have.
  Evidence: `tenting.go` `GrantsFile` (the `ConfigDir == ""` branch) and `OutdatedAgentPolicyWayForward`.

- **F5 — LOW, design.** Location: `internal/shuttleengine/tenterreach.go` `tentGuards`.
  A start whose `worktreeRoot` holds no `.git` entry of its own gets neither the prime refusal nor the code-store probes, even when it sits inside a prime or a linked checkout. An example is a standalone run whose `NewDetachedRunner` root is a target directory below the checkout root.
  The guards are keyed only on `dotgit.Read(worktreeRoot)`, which returns `ErrNotRepository` there.
  Evidence: `dotgit.go:95-100` reads only `&lt;dir&gt;/.git`; the `tentGuards` loop.

I created no throwaway repository.

Tool calls:
1. Read `GrantsFile`, `ConfigDirOf`, the `ConfigDir` assignment and tenter's layer-name constant. My context lacked `GrantsFile`'s empty-dir branch and tenter's exact layer name.
2. Read the orch runner's geometry (`orchcli` `NewRunner` and `hubgeom.ReedGeometry`), to check whether any runner's worktree root can be Bolt. It cannot from what I read, so I raised no finding.
