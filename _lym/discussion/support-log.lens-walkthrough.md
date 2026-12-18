```yaml
lens: walkthrough
outcome: reported
```

Task: walk each decision's mechanism end to end through one concrete case each, and report the steps that break.

**Findings**

1. **BLOCKING — D5 (and D2): host-started code runs never receive the cache variables.**
   - D5 moves Go's `GOCACHE`, `GOMODCACHE` and `GOPROXY` out of the policy's `env.set` and into the language row's session settings. It claims those settings reach "a session's start and a nested code run's start alike".
   - Today the session settings are read only by `hubgeom.sessionEnv` and `hubgeom.EnvEntries`, the variables an agent session runs with.
   - A gate tier run, Verify line or Drift capture that the host starts through `CodeRunConfinement` is not a session. Once the values leave `env.set`, nothing sets them for that run.
   - Walk-through: Weave's gate on the host starts tented `go test`. `GOCACHE` is unset, so Go defaults to `~/.cache/go-build` inside the private home's tmpfs. The build starts cold and fills RAM, which is the outcome D4 exists to prevent. C#, uv and npm runs lose their variables the same way.
   - Fix: name how host-started code runs get the row's cache settings, and say which runs those are.

2. **MEDIUM — D5: `GOPROXY` is never expanded.**
   - Session settings expand `~` only when a value opens with `~/` (`hubgeom.expandHome`, via `strings.CutPrefix(value, "~/")`).
   - The planned value `file://~/go/pkg/mod/cache/download,https://proxy.golang.org` starts with `file://`, so the `~` stays literal and the file proxy points at a directory named `~`.
   - `env.set` used to expand `file://~/`; session settings do not.
   - The new `{agent_cache}` token also needs a named expander that covers every consumer from finding 1.

3. **MEDIUM — D6: the `PATH` rewrite as worded misses fnm.**
   - The record says to rewrite each `PATH` entry "that is a link".
   - On Neve the entries are `/run/user/1000/fnm_multishells/<id>/bin`. The link is the parent `<id>` directory; the entry itself (`…/bin`) is not a link.
   - A check for "the entry is a link" leaves the entry alone. It still names `/run`, which no grant reaches, so `node` stays missing and D6's purpose fails.
   - Fix: resolve each entry through every link in its path (EvalSymlinks semantics) and keep the result only if it lies beneath a granted directory.
   - Neve's `PATH` also carries `/home/knatte/.local/share/fnm` itself, which D6 grants nothing on. That is harmless and not reached.

4. **BLOCKING — D9 and D1–D11: approving a policy is the operator's step, which the record never assigns.**
   - D9 has "the change" measure restores under `mode: log` in the sandbox hubs. That needs a `_tenter/grants.yaml` with `mode: log` approved in each hub, and `tenter approve` is interactive and the operator's alone ("only the operator does, from a host shell"). Turning `shuttle.tenting` on in a sandbox hub is likewise a hub-wide config write.
   - More broadly, every policy change in D4–D11 alters the file approved in every hub's `_tenter/`. With an ordinary, non-standing approval, the next start in each hub is refused until the operator copies the file and re-approves.
   - The record names neither step nor who takes it. By the rubric's run-limits rule, that is a decision crossing a run limit.
   - Fix: name the operator, or the orch from the prime, as the one who approves the measuring policy and the new shipped policy in each hub, and order those steps against the landing.

5. **MEDIUM — D9: the measurement has no proof that it reached the restore.**
   - "One tented run of the hub's gate build each with an empty agent cache" names neither where the byte figure is read from (the tenter log line or budget event) nor evidence that the gate build actually downloaded.
   - A gate build on a hub with a committed lock, or with `node_modules` or `.venv` already in the worktree, downloads nothing and measures zero.
   - Fix: require a fresh worktree with no `.venv` or `node_modules`, and name the log record that carries the sent bytes.

6. **MEDIUM — D10: the record assumes every machine has every layer.**
   - `required: true` covers every layer, not only `namespaces`.
   - The policy's own header describes behaviour "in a start without the landlock layer", and `internal/tenting/missinglayer.go` exists because layers go missing.
   - If any hub's machine lacks any layer (for example `proc`, or Landlock on a WSL2 kernel), D10 turns tenting off there for every layer, not just namespaces.
   - The fix is research, not a deferral: record which layers Neve's approvals show.

7. **LOW — D2: the nested start is assumed to inherit the session's variables.**
   - A nested start gets the cache variables only if the tented session's environment carries them and the policy's `env.keep` passes them on.
   - The Constraints say "a variable lym sets and the policy keeps", but no decision lists the new variables in `env.keep` in both policy copies. Without them the nested start's variables are dropped.
   - The policy is an allowlist, so the plan would otherwise have to discover this.

8. **LOW — D5 C#: the NuGet change needs a code-side mount change too.**
   - `NUGET_FALLBACK_PACKAGES` must hold an absolute, expanded path; NuGet does not expand `~`.
   - The host's `~/.nuget/packages` sits beneath the private home and is bound read-only there. With `NUGET_PACKAGES` moved to the agent cache this works.
   - However, the fixture comment "binds it as the global folder" also has to change in tenter. D5 names that change, so the walk-through holds once finding 2's expander exists.

**Per-decision walk-through**

| Decision | Case | Purpose |
| --- | --- | --- |
| D1 | A policy edit in lym only | Met: the test fails until tenter's release carries it |
| D2 | A tented session runs `lym gate test`, which makes a nested `go test` | Met if finding 7 is fixed (tenter sets `TMPDIR`; caches go through the agent cache) |
| D3 | A machine with `GOMODCACHE` moved | Met: no rule for the default path, the start goes on, and Go fetches through the proxy |
| D4 | Two hubs' sessions | Met: separate subdirectories; the check refuses a link |
| D5 | A host-started Go gate tier | **Broken** (findings 1 and 2) |
| D6 | `node` through the fnm multishell | **Broken** (finding 3) |
| D7 | A session reads `/etc/environment` | Met: refused. `/etc/hosts` is still read |
| D8 | `git add` in a tent | Met: no global config is read; the commit goes through the shim |
| D9 | The measurement in a sandbox hub | **Not executable by the run** (findings 4 and 5) |
| D10 | A start on Neve | Met, provided Neve has every layer (finding 6) |
| D11 | A 9 GiB write to `/tmp` | Met once tenter has `size` (ENOSPC). A nested directory falls under the outer size. |
| D12 | The landing change | Met |

**Tool calls made**

- Grepped for consumers of session settings and listed the fnm `PATH` entries: my context lacked who reads the settings and what form the fnm `PATH` entries take.
- Read `internal/hubgeom/hubgeom.go`'s `sessionEnv` and `expandHome`: my context lacked the expansion rule and whether the settings reach anything beyond sessions.
