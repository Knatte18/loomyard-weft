---
round: 2
focus:
  - "In docs/research/peer-machines-live-trial.md, check the account of the two `lym peer approve` calls in step 2 and in the faults list against internal/peercli/verbs.go (runApprove), internal/peercli/approve.go (approvePending, pairing_code) and docs/gate-farm.md (re-approve of an approved peer, --hubs and --slots). Does each claim follow from the printed output, and is anything inferred marked as inferred? Do the preamble outcome and the index entry in docs/research/README.md agree with it?"
  - "In the step 1 and step 2 sections of docs/research/peer-machines-live-trial.md, check that each item the board entry asks to record is either recorded or stated as not run or not captured: the root steps each `lym peer start` named and the repeat until none, Septim's own-user start probe, the `uname -r`, `lym machine` and `lym machine start` output, each side's join and offer output, and each side's `lym peer list` entry."
  - "In the Result text and faults list of docs/research/peer-machines-live-trial.md, check that each claim of something holding (sshd drop-in, authorized_keys lines, forced commands, permitlisten) or being WSL-only (interop check, swap check) matches lymnet/peerengine and lymnet/farmserve/probe.go and the recorded output."
---

The entries point at the report's claims about the approve path, its record of the asked items and its claims about what held.
