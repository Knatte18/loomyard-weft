# Support log — remote-gate-farm

## Interview

### Turn 1 — board and research

Read the entry, the board and the touching notes (`gate-runs-at-low-priority`, `go-build-cache-bound`, `split-slow-test-packages`, `gate-runs-retention`, `verify-parse-interleaved`, `failbatch-test-needs-git`).
No `Decision for remote-gate-farm:` note exists.
Read the three research docs under `docs/research/gate/`.
The entry's operator lines (2026-11-28 and 2026-11-29) settle the mode (one ephemeral mode), the farm server dialling out, the RAM build cache, the opt-in and the bounds.

### Turn 2 — exploration

Four subagents mapped the tier run path (`internal/gatecli`), the slot pool and run records (`internal/gateslot`), lym's existing servers and machine identity (creel, board serve, Slack relay, `machinename`), and the PATTERN backgrounds that bind a new verb, keys, processes and files.
Findings that shaped the design: no executor seam exists today; slot locks are per hub; run records carry no host; no machine-to-machine TCP exists; `gitrepo` lists untracked files but has no tracked-plus-untracked helper.
Checked on Neve: unprivileged user and network namespaces work; core(5) says `RLIMIT_CORE` is ignored for a piped core dump, and Neve's `core_pattern` is a pipe.

### Turn 3 — design, autonomous

No operator answers in this mode; every pick is in the question ledger as an auto-pick.

### Turn 4 — parent decision (creel #3832 from `ly:orch`, operator decision 2026-11-29)

The operator runs exactly one command on Septim, once, from the Windows shortcut; everything else is automatic:
the farm finds the caller and reconnects by itself with no address typed by hand;
the caller updates the farm server by sending its own build on a version or protocol mismatch;
the caller provisions what a tier run needs, so nothing is installed by hand beyond the base distro.
Answered in #3833 with the interpretation below, and folded in as D2 (pairing), D3 (discovery and redial), D7 (self-update) and D8 (provisioning).
Interpretation: the one command is a shortcut target `lym gate farm pair` prints, carrying the caller's candidates and token; the OS packages a run needs (gcc, git, tmux, jq) cannot be shipped from Neve's newer Ubuntu, so the farm installs them with apt as root at the caller's request, and runs drop to an unprivileged user.
This replaces the first draft's manual token copy, `--dial` flags, hand-installed toolchain and shipped runner binary.

### Turn 5 — lens review

Six forks reviewed the record; their reports are in the `support-log.lens-*.md` files. Every fork returned a report. Findings, merged across lenses:

- Runner env drops lym's own entries (test-cache-off `GOFLAGS`, run marker, build-server-off) — existing-paths 1 (BLOCKING), interactions F1, walkthrough, bound-breaker 2: fixed in D11, which now sends the gate-built env minus session-inherited entries; criterion checks the test-cache-off flag.
- Sent entries could override the RAM redirections — bound-breaker 3: fixed in D11, the runner's redirections win.
- Stray check, prebuild and retries sit above the seam — existing-paths 2, walkthrough (prebuild): fixed in D12, the seam wraps a whole tier attempt.
- Commands rendered with local paths (`dir`, env values) — walkthrough: fixed in D12, rewrite under the run directory or run locally.
- `retryTier` composition with the no-verdict rerun — existing-paths 3, interactions F6, bound-breaker 11: fixed in D17, one local rerun total.
- ENOSPC mid-run gives a false red — walkthrough: fixed in D12 and D17, a low-free-space flag makes it no verdict.
- Trim never runs under steady load; binaries and logs untrimmed — interactions F2 and F3, walkthrough, bound-breaker 9: fixed in D13, one bound, grants held back until a trim.
- No-verdict records skew the median; narrow runs bias the farm's median — interactions F4, bound-breaker 4: fixed in D15, records of the same gate key that reached a verdict.
- Local "waiters ahead" undefined; farm holders' medians unknown to a second caller — interactions F8 and F9, walkthrough, bound-breaker 10, leanness aside: fixed in D15, the pool's priority tickets locally and caller-sent run times on the farm.
- Move between queues races a grant — bound-breaker 10: fixed in D14, a late grant is released.
- Priority ticket and Wait record for a farm-queued call — existing-paths 6: fixed in D14.
- `chooseCap` misreads mixed-host records — existing-paths 4: fixed in D15, the longer host figure.
- Dead gate client leaves its runner running — bound-breaker 5: fixed in D14 and D12, the run is cancelled and the slot freed after the runner exits.
- Listener exit on binary replace cuts runs — interactions F5, bound-breaker 6: fixed in D4, a drain; socket version mismatch runs locally.
- runproc role in the end chain — existing-paths 5: fixed in D4, ended by hibernate and hub stop.
- Head-of-line blocking and heartbeat behind large frames — bound-breaker 7, walkthrough D2: fixed in D3, 64 KiB frames and an 8 MiB per-run buffer.
- Token bound too narrow without frame integrity — bound-breaker 8: fixed in D5, a per-frame MAC; confidentiality bound named as the closed network.
- Shipped runner may not start on Septim's glibc — bound-breaker 1: fixed in D7, the probe before a self-update swap.
- Ambient capability step unstated — walkthrough, bound-breaker: fixed in D11, which now needs no capability: the root server creates the namespaces and the runner drops to the run user.
- tmux socket path length — interactions F7: fixed in D10, short root and run names.
- One token for several dial addresses — walkthrough D4: fixed in D2 and D3, one token per hub, one pairing per hub on the farm, and the candidate addresses carried in the pairing.
- Batch guard step's host unstated — walkthrough: fixed in Scope, it stays local.
- `info/exclude` patterns not sent — bound-breaker 14: fixed in D10.
- Two hubs on one port — bound-breaker 15: fixed in D4, the bind failure is shown in status, and in D6, pair picks a free port.
- `RLIMIT_CORE` only on the runner — bound-breaker 13: fixed in D11, the server too.
- `wsl-crashes` cited as fact — bound-breaker 12: fixed in D11, cited as the study's unverified claim.
- `git init` against "no checkout" — board-scope 1: fixed in D10, the repository holds no history or object of the caller's.
- Shipped runner against "only rendered commands" — board-scope 2: rejected, the entry itself moves the guards onto Septim; the parent decision's self-update now makes the server the caller's build.
- Mirrored-network figure in D6's rationale — leanness 1: fixed, the figure is cut and the doc cited.
- rsync clause in D7's rationale — leanness 2: fixed, cut.
- "No TLS" framing — leanness 3: fixed, D5 states the stream is not encrypted.
- D8 rationale repeats its list — leanness 4: fixed, trimmed.
- Notes for the plan writer hold code locations — leanness 5: fixed, the section is removed and the locations moved to `relevant.md`.
- Constraints echo D11's rationale — leanness 6: rejected, D14's rationale names no PATTERN entry, so the claim is stated once.
- Auto-mode assumptions repeat decisions — leanness 7: fixed, those two bullets are removed.
- Goal's bound echoes D17 — leanness 8: no change, the lens asked for none.
- Interview turn 2 — leanness 9: no change, the lens asked for none.

### Turn 6 — parent correction (creel #3848 from `ly:orch`)

The farm server is not `lym`: it is its own program with its own binary, which may live in this repository and share packages; `lym` keeps the caller side.
Answered in #3850 and folded into D1, D7, D12, the Constraints and the PATTERN changes: `cmd/lymfarm` with serve and runner modes, the attempt machinery moved into `internal/gaterun`, the caller sending the `lymfarm` installed beside its `lym`, and `PATTERN-cli-cobra` naming the one other program.

The lenses reviewed the first draft, before the parent decision of turn 4 and the correction of turn 6. Pairing, discovery, self-update and provisioning (D2, D3, D7, D8) were written after them and had no lens review.

## Rejected alternatives

- **SSH and rsync into WSL2 (the study's design).** Needs an inbound port, a portproxy or mirrored networking; the operator chose a farm server that dials out.
- **LAN broadcast or multicast discovery.** WSL2 on NAT sits behind Windows' NAT and receives no LAN broadcast, so it cannot hear an announcement.
- **One TCP connection per slot or per run.** Avoids a multiplexer, but the entry names one held connection.
- **TLS on the farm connection.** The network is closed by the operator's confirmation; a token proof and per-frame MAC give authentication and integrity without certificates.
- **A runner binary shipped per run beside a fixed server.** Superseded by the parent's self-update decision: the server is the caller's build, so it serves as the runner.
- **Shipping gcc, git or tmux binaries from the caller.** The caller's binaries need the libraries of the caller's release, which the farm's need not match; Septim's upgrade to Neve's Ubuntu 26.04 makes them match only for now.
- **A firewall rule inside WSL2 for network reach.** A rule a run cannot check; a per-run namespace is enforced and tested in code.
- **Queue on both machines and drop the loser (the study).** Takes whichever slot frees first, not the machine expected to finish first, which the operator asked for.
- **A per-run empty build cache or a dependency-only cache.** The operator allowed a kept RAM cache inside WSL2.
- **rsync deltas into a kept per-worktree directory.** Keeps code between runs and saves little against a 1.5 s full send.
- **A shortcut target that carries the pairing.** The shortcut dialog's Target field was taken to hold 260 characters (Windows' `MAX_PATH`), unverified, since Neve has no Windows to check it on.
  A loader target that carried the token, a start script's digest and three candidates and fetched the script over `/dev/tcp` measured 376 characters, and about 280 with one candidate, a truncated digest and a base64 token, so the pairing cannot travel in the target.
- **Refusing a start while the `WSLInterop` binfmt entry exists.** WSL2 may register it for the whole VM whatever the distro sets, so a Septim set up as D19 says could never start the farm; D9 reads `wsl.conf` instead.
- **Refusing a run's `RLIMIT_CORE` change with `EPERM`.** A test script that runs `ulimit -c 0` would fail; errno 0 skips the call and keeps the limit at 1 (D11).
- **A RAM root seam answering recorded mount-table lines.** A recording names the mount point it was taken at, which a test may cut but not rewrite, while the non-root mode keeps its RAM root in a directory the test names; a tmpfs mounts for real inside an unprivileged user namespace.

## Review rounds

_No rounds yet._

## Question ledger

- Where does the farm's slot count live, with no hub on Septim? Auto-pick: the server's own count, two slots per 16 hardware threads, sent in its hello (D6).
- How does a farm authenticate, and the caller? Auto-pick: a mutual HMAC challenge over the pairing's token and a per-frame MAC, no encryption (D5).
- One connection or several? Auto-pick: one held connection with run-tagged frames, as the entry says (D3).
- Who listens on the caller's machine? Auto-pick: one hub listener, started on demand by a gate call or the pairing (D4).
- How do the farm's guards stay equal to the caller's? Resolved by the parent decisions: `lymfarm` shares `internal/gaterun` with `lym`, self-updates to the caller's build and runs itself as the runner (D1, D7, D12).
- How does the farm find the caller with no address typed? Auto-pick on the parent decision: candidates in the pairing command, refreshed on each connect (D2, D3).
- How does the first server binary reach a base distro? Auto-pick: the pairing snippet fetches it from the listener over bash's `/dev/tcp` (D2).
- How are OS packages provisioned? Auto-pick on the parent decision: the farm installs them with apt as root at the caller's request (D8); told to the parent in #3833.
- How is "no network reach beyond the caller" ensured? Auto-pick: a loopback-only network namespace per run, with its own PID and mount namespaces; a farm that cannot create them serves nothing (D11).
- How are crash dumps kept off Windows? Auto-pick: `RLIMIT_CORE` 1, which the kernel honours for a piped dump, held at 1 by the seccomp filter (D11).
- How does a tree without a checkout pass the stray-file check and git-using tests? Auto-pick: `git init` with no commit in the run directory (D10).
- How are modules supplied for a run? Auto-pick: the caller sends missing `cache/download` entries; the farm uses them as a file proxy (D13).
- How is the RAM cache bounded? Auto-pick: an LRU trim over one bound, holding grants back until active runs end (D13).
- How is "expected to finish first" computed? Auto-pick: per-host medians by tier and gate key plus a simulated queue wait, a tie to the farm, a 10 % move margin (D15).
- Which runs may go? Auto-pick: every `go-json` tier run; non-tier holders, inherited-slot calls and `vstest` stay local (D16).
- Is the toolchain provisioned? Resolved by the parent decision: yes, from the caller (D8).
- Is the Septim trial in this run? Auto-pick: no, filed as a board note, since only the operator starts the farm (D21).
- Does the task add a glossary term? Auto-pick: yes, farm (D20).
- How does the pairing reach Septim when no shortcut target holds it? Parent decision (#3875): one command pasted once writes a root-only start script and creates the shortcut with a short fixed target (D2); PowerShell runs it, since interop is off inside WSL2.
