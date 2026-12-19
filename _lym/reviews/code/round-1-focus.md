---
round: 1
focus:
  - "Granting boundary of `lym peer slots`: check `refuseGrant` against the record's words (--yes taken only outside every strand and tent, refusal as approve's). Then search for every place outside the diff that lists the granting peer verbs (shell guard rules, role or session texts, help, docs, PATTERN files) and settle whether `slots` is missing from any."
  - "`slotsOnlyWayForward` in internal/peercli/approve.go: settle whether it names `slots` exactly when the peer is approved and only the cap differs. Walk each input approve can change (offer token, pending offer, hubs, omitted --slots, anything else an approval writes), and check which of these conditions a test holds."
  - "`runSlots` and `peerengine.SetSlots` against `runApprove` and `Approve`: settle whether the side effects and result notes of a cap change match what an approval does for the same change (policy write, farm-user and setup notes, serving mode, running server resize), and whether the values shown before the yes can differ from what is written."
  - "Text consistency: compare the changed doc comments, help Long, docs/gate-farm.md, docs/overview.md and PATTERN-peer-join.md with the code's behaviour and with each other, including remaining text that still says a cap is changed only through `approve`."
---
Seeded from the decision record's Change list and a first look at the committed diff. No verdict is implied by any entry.
