---
round: 2
focus:
  - "internal/gitrepo/handpush.go, PushArgs and parsePlannedPush: can any caller argument or source form (negated or abbreviated flags, refspecs holding more than one colon, blob or tree sources, submodule recursion) send objects before the secret check runs, or send objects it never reads?"
  - "internal/gitrepo/handpush.go, PushArgs: is the commit that the check read the commit that is transferred, and does pattern/PATTERN-fabric-boundary.md state every push path for which that does not hold?"
  - "internal/fabricengine/secretfiles.go (commitsAddingSecretTexts) with internal/secretform: is a private key found when a commit adds only part of it, such as a body between an unchanged header and footer?"
  - "internal/secretform/secretform.go: do the token patterns match the formats the services named by the board entry issue today, and do the placeholder rows still pass?"
  - "internal/fabricengine/remoteteardown.go, internal/fabricengine/pendingteardown.go and internal/pairteardown/handover.go: what else still runs or is skipped when a records tag or the prime's records push is refused over a secret?"
  - "internal/fabriccore/secretpush.go (SecretFileError) and internal/fabricengine/handpush.go: does each step a secret refusal names work from where the reader stands, inside and outside a hub, and for code, records and board checkouts?"
---

The entries cover the areas where this round's gating findings sat.
