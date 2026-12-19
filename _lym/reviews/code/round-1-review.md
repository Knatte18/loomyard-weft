---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: docs/research/trial-step3-rer-1b9c97-decisions.md:11
    summary: The added outcome clause states a cause rather than what was done because of the study, and names no landing commit or slug, which the index's outcome definition that PATTERN-research-preamble binds requires; the index entry at docs/research/README.md:419 repeats it.
    fix: "In docs/research/trial-step3-rer-1b9c97-decisions.md line 11, replace the clause after the last semicolon with: the session_bytes overruns are traced to tented .NET restores, and docs/tenter-network.md records their measured basis (`tent-session-bytes-overrun`). Make the same replacement in docs/research/README.md line 419, keeping its backticks around `session_bytes`. Keep status open and the entry's opening word open; leave the report body unchanged."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: docs/tenter-network.md:116
    summary: The new bullet words its claims more strongly than the evidence and gives no traceable basis. It says every restore opens 16 tunnels and sends 31 KB, which tenting-dotnet-nuget-denied contradicts with a one-tunnel 2,566-byte restore. It states 31 KB as an observed send, but it is 16 × 1935 extrapolated, since no logged start sent over about 16.7 KB. It says a smaller budget cuts every restore, while 21 of the 27 overrun starts ended with status 0 and dotnet build passed in that trial.
    fix: "Rewrite the bullet at docs/tenter-network.md lines 116-118 so it states what was measured, where and when, and no more. Name the source: tenter's proxy events of the lym-agent policy on 2026-12-18 and 2026-12-19, for tented .NET restores on the C# sandbox hub. State the measurement: each restore opened 16 tunnels to `api.nuget.org` at once, and each tunnel sent about 1.9 KB before its first package request, so a whole restore would send about 31 KB; no start in that log sent more, because the 16384 budget cut it first. State the effect in tenter's own terms: a write past `session_bytes` closes its tunnel and every later untrusted tunnel is refused. The restores measured then still ended with status 0. State as an expectation, not a measurement, that a restore which must download a package would fail. Keep the Claude Code figure, about 2 KB per session to untrusted hosts and at most about 4.2 KB, with the same source. Do not say every restore opens 16 tunnels: docs/research/tenting-dotnet-nuget-denied.md lines 111-114 record a tented restore with one connection and 2,566 bytes. Unverified: what makes a restore open 16 tunnels rather than one, such as an empty NuGet HTTP cache in the private home. Name a condition only if it can be shown from that report or the log."
---

### [BLOCKING] Research preamble outcome names no slug and records a finding, not an action

**Location:** `docs/research/trial-step3-rer-1b9c97-decisions.md:11`, and the index entry at `docs/research/README.md:419`.

**Issue:** `pattern/PATTERN-research-preamble.md` says the index defines each field.
`docs/research/README.md` defines `outcome` as what was done because of the study, each item with its landing commit or slug.
The added clause, "the session_bytes overruns were tented .NET restores, which send about 31 KB before their first package request", states a cause and carries no slug.
The trailing "send about 31 KB" also repeats the extrapolation F2 covers.
Since PATTERN-research-preamble is a listed constraint, this is BLOCKING.
The status and the index entry's opening `open` are correct.
The report body, which still says the overruns were not found in the logs, is correctly left unchanged.

### [MEDIUM] tenter-network.md bullet overstates and does not trace its figures

**Location:** `docs/tenter-network.md:116`

**Issue:** I checked each figure against `~/.local/state/tenter/lym-agent-events.jsonl` and tenter v0.13.1's `docs/network.md`:

- **16 tunnels:** measured. Start `T4GFETU2OGGWPF6MJSWMIKFHVL`, the `cs` drift capture at 21:09:01, opened 16 tunnels to `api.nuget.org`.
  The tunnels that ran closed at `bytes_out` 1935, and the rest closed at 106 after the budget was spent.
- **31 KB:** extrapolated, as 16 × 1935.
  Grouping close events by start and keeping starts over 20000 bytes returns none, so no start sent 31 KB.
- **About 16.7k per overrun:** consistent with 31 KB.
  Under `enforce`, a `budget` event's `amount` is the running total at the write that crosses 16384, so each overrun is the cut point partway through one restore.
- **"Cuts every restore":** true of the tunnels, per tenter's `docs/network.md:301`, but a reader takes it to mean the restore fails.
  21 of 27 overrun starts ended with status 0, and the trial report says the drift capture passed and `dotnet build` succeeded (`docs/research/trial-step3-rer-1b9c97-decisions.md:39-40`).
- **"Every restore" opens 16 tunnels:** contradicted by `docs/research/tenting-dotnet-nuget-denied.md:111-114`, which records a restore with one tunnel and 2,566 bytes.
- **About 2 KB per Claude Code session:** holds. The 60 starts that never reached `api.nuget.org` had a median of 1984 bytes and a maximum of 4178.
- **Traceability:** the page names no date or source for any figure, and the repository holds no record of the measurement.
  A reader cannot trace the figures, which the record's ask to record the measured basis implies.

## Rejected

- affected-set finding 3, that `docs/research/tent-grants-by-tool-query.md` needed a preamble update: that study asks for restore bytes to be measured under `mode: log` and then for the budgets to be set. This diff does neither: its figure is extrapolated under `enforce`, and the budget is unchanged. So it does not act on that study.
- Commit `4456baa8d` claims the policy now sets 1048576: `bdd61ed3f` reverses the claim in its own message, and amending pushed history is refused. The change description does not claim the budget is fixed. The `Root-Cause:` trailer on `bdd61ed3f` names the docs gap that the net diff fills.
- Focus 3, the shipped 16384 against the page's 1048576: not a defect. The page's block predates the diff and is the policy the page tells the operator to merge. The last ruling settles that the shipped value stays 16384 for now, and nothing in the changed lines claims a shipped value.
- Merge danger `two-way` / `docs`: correct for a docs-only diff that changes no format, setting or data.
