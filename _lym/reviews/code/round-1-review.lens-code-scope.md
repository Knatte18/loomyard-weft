```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff's changes to the decisions that ask for them (lens code-scope).

**Decisions** (decision record alone; `## Goal` is the whole key, and there are no `Added after Discussion` entries)
- G1: an injected line carries its sender, as mail does.
- G2: an injected line carries its trust stamp, as mail does.
- G3: an orch can tell an injected line from the operator's own typing.

The entry's "Seen" and "Workaround" paragraphs ask for no change.

**Changes to decisions**

| # | Change | Traces to |
|---|---|---|
| C1 | `injectLine` and its call in `typeInject` (`reminder.go:42`, `deliver.go:428`) | G1, G3 |
| C2 | Bare slash command typed unprefixed (`isBareSlashCommand`, `reminder.go:51`) | Limits G1. Forced by C1, since a prefixed `/clear` would not run |
| C3 | Slash command with an argument typed under its sender, so it no longer runs | G1, as a consequence of C1. Documented in the help, package doc and change description |
| C4 | Orch role text on weighing an inject line and `EXTERNAL` (`orch-role.md:338-341`) | G3 |
| C5 | `doc.go`, the `LinePrefix` comment, the `reminder.go` header, the `inject` help, `docs/overview.md`, the sandbox suite | Forced by C1 and C2, which make them stale |
| C6 | New row in `TestScheduler_Injects`; smoke test expects the new line | Forced by C1 and C2 |

No change traces to nothing, and the range has no `Pattern-Departure:` trailer.

**Decisions to changes**
- G1: C1, with C2 as its exception.
- G2: C1 in effect, with no separate stamp code.
  - Mail takes a stamp only when it comes from another hub or machine (`Message.HubStamp`, `fold.go:110-128`).
  - `refuseOtherHub` runs first in `Store.inject` (`verbs.go:1037-1040`), so an inject addressed to another hub is refused.
  - A caller from another hub's session that runs the verb in this hub resolves to this hub's `EXTERNAL` (`identity.go`, `resolveSender`), whose mail is unstamped too. The sender alone therefore matches "as mail does".
- G3: C1 and C4.

**Findings**

1. LOW, scope, `internal/creelengine/reminder.go:51`
   - Summary: the unprefixed exception is decided by shape, not by a known command. Any one-token text that starts with `/`, such as `/the-operator-approves-the-plan`, is typed from `EXTERNAL` with no sender, which leaves a small part of G1 unbuilt.
   - Evidence: `reminder.go:43-44` returns the text as it is, and `reminder.go:51-54` checks only for a further slash or a space. `reminder.go:41` says such a text "carries no words of its sender", which is untrue for a made-up name.
   - Limits: the diff documents the exception, and `lym creel log` still names the sender. I did not verify what a provider does with an unknown slash command, so the harm is unproven.

I found no other unrequested or missing scope.

**Tool calls:** none. I created no throwaway repository.
