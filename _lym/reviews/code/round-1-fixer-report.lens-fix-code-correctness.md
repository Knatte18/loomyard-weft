```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code changed by the F1 fix (fix-code-correctness lens).

**Findings**

1. **LOW**: the new no-package-tool refusal never re-reads the tool versions, so it can outlast an upgrade of git or tmux.
   - **Changed text:** `internal/farmserve/provision.go:465-470`, the `toolBelowFloor("fails lym's floor, and the farm has no package tool")` call in `machine.provision`.
   - **Trace:**
     - The first Provision has git `2.40.1` and wants `jq`. `m.state` reads and caches the tool lines (`toolsRead = true`), `install` is `[jq git]`, and the branch refuses with "upgrade git on the farm machine, then run `lym gate farm pair` …".
     - The operator upgrades git while the same server is still running.
     - On the next Provision, `m.state` returns the cached `2.40.1`, `install` again holds `git`, and `toolBelowFloor` reads the same cache. It refuses again.
   - **Cause:** the only `forgetToolLines` call is at `provision.go:479`, after an install, which this branch never reaches. On the install path, the next Provision installs again and re-reads, so an upgrade is seen there.
   - **Does `pair` restart the server?** The `Run` doc in `serve.go` says a start that finds the lock held hands its pairing to the running server, which keeps its `machine` and so its cache. I did not read the `lym gate farm pair` start script, so whether it stops a running server first is unverified.
   - **Reach:** only the non-root mode.
   - **Possible change:** call `m.forgetToolLines()` in the branch before `toolBelowFloor`. The review's "no forgetToolLines call is needed there" holds only within a single Provision.

**Checked with no defect**
- With git below the floor and no package tool, `provision` returns `nil` and a cause that has the expected prefix and a way forward.
- When both tools meet the floor, or their lines are empty because `readTools` failed, and only `jq` is missing, it logs and returns `[]string{}, ""`.
- On the install path the refusal text is byte-identical to the old one.
- Both callers of `toolBelowFloor` pass the new argument.
- The added row `AGitBelowTheFloorWithNoPackageTool` failed in the parent's red check with the branch's call removed, and the tier 1 run passed 247 of 247 with it in place before the commit.

**Tool calls**
- One Bash call: a grep for `forgetToolLines` and `toolBelowFloor` across `internal`, and for `farm pair` restart wording in `docs/gate-farm.md`. My context did not show the full set of callers or that doc. The doc lines it returned did not settle the restart question.

No throwaway repositories were created.
