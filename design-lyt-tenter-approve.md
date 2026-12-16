# Approve lyt's new tenter policy

`lyt-tenter-approve` · Note · user, shuttle · done

## Step

lyt's `_tenter/grants.yaml` now holds lym's shipped agent policy of ec61c79ff (lyt Bolt commit a8380f1).
Approve it from a host shell, outside every tent, in `/home/knatte/Code/lym-test-LYMHUB/_bolt`:

1. `lym tenter approve --revoke-standing`, since lyt's earlier approval was standing,
   and a nested start, which a tented gate call makes, refuses a standing approval.
2. `lym tenter approve`, an ordinary approval of the new policy.

The second lyt trial waits on this step.
