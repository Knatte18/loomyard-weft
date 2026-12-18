```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fixer carried out (F1–F5).

Findings:

1. **MEDIUM**: `contracts/specs/gate-timed-host-spec.md`, the "run again" and "whole comparison" sentences (F3's proposal). A before/after comparison can have one side that `--host farm` can never serve, and the rule then has no terminating step.
   - `farmBar` keeps a call "in a plain git worktree of the hub's repository" local (`internal/gatecli/farmroute.go:234`; temp checkout at `:232`).
   - A before measurement runs in a checkout the parent makes outside the worktree: the darn lists say "ask your parent for a checkout of that commit outside it", and `role-run-calls.md` says "Make that checkout a worktree of its own".
   - If that checkout is a plain worktree, the before run always prints `host local` and the after run prints `host farm:&lt;m&gt;`. The spec says the differing run "is no figure of the comparison and is run again", so it loops.
   - The fallback does not fire, because not "every `--host farm` call of the package's comparison runs `host local`". A bar on one side only, such as old-commit dependencies that cannot be sent, does the same.
   - The reruns also exceed "Run only the calls your parent's answer allows, within the limits it sets" in both darn lists, and the spec gives no stop or report step for this case. It does so only for "no farm is connected".
   - A fix would be: when any side of a comparison is barred from the farm, the whole comparison runs `--host local`; a rerun that still differs is reported to the parent.

2. **MEDIUM**: `internal/gatecli/timedhost.go` `timedHostCaveat` with the spec (F5's proposal). The caveat removes the only way forward the message gives, and the spec it cites gives no other.
   - Take the `.NET` refusal in `farmattempt.go`: a package a restore cannot fetch makes every `--host farm` call "cannot run on the farm".
   - The caveat says a timed call "is not repeated that way, as lym gate timed-host-rule says".
   - The spec allows `--host local` only when "no farm serves the package", the record names local times, or every farm call "runs `host local` for a bar the gate names". A refused call runs nowhere and prints no summary line, so none applies, and the spec's one failed-call step covers only "no farm is connected or expected".
   - The same holds for the carried tool-skip failure (`farm run lacks &lt;program&gt;`).
   - The spec also never says "not repeated with `--host local`", so the attribution is only implied by "one `--host` value".
   - A fix would be a spec sentence: when the farm cannot run one call of a comparison (refusal or a missing program), run the whole comparison, earlier calls included, with `--host local`.

F1, F2 and F4: no findings.

Tool calls:
- One grep over `internal/gatecli` and `contracts/orchrole` for the temp-checkout and plain-worktree bars and for how the parent's checkout is made. My context held only the `farmdoc.go` prose, not the bar's code.

I created no throwaway repositories.
