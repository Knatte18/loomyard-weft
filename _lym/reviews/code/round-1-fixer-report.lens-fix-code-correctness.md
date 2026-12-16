```yaml
lens: fix-code-correctness
outcome: reported
```

No findings.

I ran each changed branch with one input:
- **F2 (`Approve`, `Revoke`, `SetServing`):** `writeSetupScript` now runs first. It renders from `next` alone (`policyText(record)` at `internal/peerengine/setup.go:244`) and never reads the policy file. A render or write failure now leaves the policy file untouched.
- **F3 (`setForward`):** a failed ask passes port 0, so the recorded port stays. `forwardCandidates` still returns the old port's address, as it already did after a claim failure. The existing "APortAskThatFailsIsTheCause" row expects port 0 and still holds, because no port was recorded before that ask.
- **F4 (`openLink`, `askHubs`):**
  - An exit 0 with no pairing now yields `the session ended before it gave a pairing`, with no `%!w(&lt;nil&gt;)`.
  - `askHubs` with `{}` and no error now yields `the answer holds no hub list`.
  - A decode failure keeps the `%w` form.
  - The case order is correct.
- **F5 (`runLink`):** names are counted over all live hubs, as `hubToLink` counts them, and only a unique short name that admits the peer is listed.
- **F6 (`dialGuarded`):** the `Control` hook receives the resolved `ip:port`, and `SplitHostPort` handles IPv6. With `AnyLoopback` set, `barsLoopback` returns false and nothing is barred. A non-loopback host never reaches the policy read. `Run` no longer defaults `opts.Dial`, and `dial.go:202` was its only user, so no caller sees nil.
- **F1 and F6 tests:** both fail with their code broken, per the parent's red-check. The "no stanza" row passes either way, but that is expected for a row that only covers stanza parsing.

Calls I made beyond my context:
1. Read `internal/peerengine/setup.go` (`writeSetupScript`, and a grep of `renderSetupScript` for policy use): to check that moving the script write first does not depend on the policy file. The context did not hold `setup.go`.

I created no throwaway repositories.
