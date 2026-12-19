```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the diff, three docs files and no code.

**List: each change, the case I ran, and whether it holds**

- `docs/tenter-network.md:116`, "A .NET restore sends about 31 KB before its first package request, since it opens 16 tunnels to `api.nuget.org` at once."
  - Case: start `T4GFETU2OGGWPF6MJSWMIKFHVL` in `~/.local/state/tenter/lym-agent-events.jsonl` opened 16 tunnels to `api.nuget.org` within about 140 ms.
  - The tunnels that ran to the cut closed at `bytes_out` 1935. The rest closed at 106, refused after `session_bytes` was spent.
  - 16 × 1935 = 30960, so "about 31 KB" is that product.
  - No start in the log sent more than 20000 bytes: grouping the close events by start and keeping those over 20000 returned `[]`.
  - Verdict: the 16 tunnels are measured. The 31 KB total is extrapolated from the size of each tunnel, and the bullet states it as an observed send. LOW.
- `docs/tenter-network.md:117`, "so a `session_bytes` below that cuts every restore".
  - Case: the restores in the log under `session_bytes: 16384` with `mode: enforce` (`internal/tenting/agentpolicy/grants.yaml:478-480`).
  - Tenter v0.13.1 `docs/network.md:301` says a write past `session_bytes` closes its tunnel and every later untrusted tunnel is refused. So the restore's tunnels are cut.
  - Of the 27 starts with a `session_bytes` budget event, 21 ended with status 0. `T4G…` is the `cs` drift capture, which the trial report says passed (`docs/research/trial-step3-rer-1b9c97-decisions.md:39`), and `dotnet build` succeeded inside the tent (`:40`).
  - The restore itself did not fail. Its network fetch was cut, and it went on, according to the change description, from the host's NuGet cache.
  - The bullet gives no cache condition, so a reader takes "cuts every restore" to mean every tented restore fails under the shipped 16384. The trial the page draws on shows the opposite.
  - Verdict: the claim is stronger than its evidence and partly contradicted. MEDIUM.
- `docs/tenter-network.md:118`, "A tented Claude Code session alone sends about 2 KB to untrusted hosts."
  - Case: the 60 starts that never reached `api.nuget.org` had a median `bytes_out` of 1984 and a maximum of 4178.
  - Verdict: holds.
- `docs/research/trial-step3-rer-1b9c97-decisions.md:11`, the preamble clause "the session_bytes overruns were tented .NET restores".
  - Case: of the starts with a `session_bytes` budget event, 0 did not reach `api.nuget.org`.
  - Verdict: the cause holds. The trailing "about 31 KB" carries the same extrapolation as the line 116 finding and needs no separate finding.
- `docs/research/README.md:410-411`, the same clause in the index entry.
  - Verdict: it agrees with the preamble. The entry still opens with `open`, so the status check holds.
- Whether 31 KB agrees with the overruns of about 16.7k.
  - Case: under enforce, a budget event's `amount` is the running total at the write that crosses 16384, for example 16695 at conn 7.
  - Verdict: it agrees. The 16.7k overruns are cut points below the 31 KB a full restore would send, not separate measurements of it.

**Findings**

1. MEDIUM, design. `docs/tenter-network.md:116-117`. The bullet says a `session_bytes` below 31 KB "cuts every restore". The log and the trial report show restores under the 16384 budget had their tunnels cut and still ended with status 0, and `dotnet build` passed. A reader is led to think every tented restore fails today, and the bullet gives no host-cache condition.
   - Evidence: `~/.local/state/tenter/lym-agent-events.jsonl`, start `T4GFETU2OGGWPF6MJSWMIKFHVL` (`"event":"end"…"status":0`); 21 of 27 overrun starts ended with status 0; `docs/research/trial-step3-rer-1b9c97-decisions.md:39-40`; tenter v0.13.1 `docs/network.md:301`.
2. LOW, design. `docs/tenter-network.md:116`. "sends about 31 KB" states an extrapolation (16 × 1935) as an observed send. No start in the log sent more than 20000 bytes, because the budget cut every restore at about 16.7 KB.
   - Evidence: `~/.local/state/tenter/lym-agent-events.jsonl`, the close events of `T4G…` (`bytes_out` 1935 or 106), and the per-start sum over 20000 returning `[]`.

Tool calls: none. My inherited context already held every reading above.

No throwaway repository was created.
