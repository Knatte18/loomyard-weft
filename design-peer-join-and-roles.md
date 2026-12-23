# One opt-in per machine: lym peer join with a role, and peers learned over the tailnet or SSH

`peer-join-and-roles` · Task · feature, farm, gate, creel, process, claude, heddle, docs, pattern

Decision record: [Sketch](decision-peer-join-and-roles.md)

Depends on: [`farm-faults-are-infra-faults`](design-farm-faults-are-infra-faults.md), [`farm-window-says-nothing`](design-farm-window-says-nothing.md), [`dobby-pass-wave-c21aa2-decisions`](design-dobby-pass-wave-c21aa2-decisions.md), [`heddle-launch-la-followup-a3d1c9`](design-heddle-launch-la-followup-a3d1c9.md)

Filed from the Sketch `peer-one-opt-in`.

Takes: Today's peer record, offers, approvals and peer link in lymnet/peerengine and lymnet/peerservice, and the refusals farm-faults-are-infra-faults leaves in internal/gatecli and lymnet/farmcore.
Today's carriers of gate runs stay as they are in this part: the farm server's dial to the hub listener, the login to the farm user and the own-user relay session per hub. The role alone decides which peers they serve, and the link keeps naming what they read, such as the listener's address, until peer-carried-farm-runs replaces them.
The four gate.farm keys keep their meaning until farm-hub-one-switch, so a hub still names its farms in gate.farm.peers.
Delivers: D1: join and leave with every flag but --relay, which D18 brings, and without the form that takes the name of a machine found on the local network, which D17 brings.
D2: both halves of the role, checked at placement and at every lease; the lease's check of the hubs the link names comes with D7.
D3: learning, the key proof and the encryption of the link; the encryption of each farm connection comes with D6.
D4: whole.
D5: whole for the link, with lym peer admit and the restricted key line; the farm connections over it come with D6.
D8, D9, D10 and D11: whole, but for what a blocked or forgotten relay drops, which D18 brings.
D14: lym peer offer, approve, revoke, serve and today's groundwork join go, and lym peer list shows role, link and the runs possible each way; the gate farm verbs go in farm-starts-own-server.
D15: a machine paired today reads as not joined, and its join drops the old approvals, keys and key lines; step 3, the farm user's script, comes in farm-starts-own-server.
D16: the lines peer, opt-in and peer service, and the removal of pairing code; the lines role and relay come in peer-lan-and-relay, since both name relaying.
While the farm user's login still takes peer keys, the policy lists only peers that --farm-for covers.
The entry PATTERN-gate-farm keeps its text in this part, and peer-carried-farm-runs rewrites it.
The pages of docs/gate-farm.md on pairing and peers describe the join.
Exports: The role, block and pool members of the peer record in lymnet/peerengine, called by internal/peercli, lymnet/peerservice, lymnet/farmserve, internal/gatecli and internal/machinecli.
The proven and encrypted connection in lymnet/farmwire, called by lymnet/peerservice.
The node ID of lymnet/tailnet, called by lymnet/peerservice.
The verbs join, leave, block, forget and admit, called by the operator, and link, called by the forced command.

The part changes these packages:

- lymnet/peerengine (about 1000 changed lines)
- lymnet/peerservice (about 950 changed lines)
- lymnet/farmwire (about 250 changed lines)
- lymnet/tailnet (about 40 changed lines)
- lymnet/farmcore (about 130 changed lines)
- lymnet/farmserve (about 120 changed lines)
- lymnet/testkit/farmkit (about 60 changed lines)
- internal/peercli (about 1000 changed lines)
- internal/gatecli (about 180 changed lines)
- internal/gateslot (about 5 changed lines)
- internal/machinecli (about 80 changed lines)
- internal/creelcli (about 70 changed lines)
- internal/creelengine (about 70 changed lines)
- internal/shellguard (about 40 changed lines)
- internal/shuttleengine/claudeengine (about 15 changed lines)
- internal/stopclass (about 5 changed lines)
- internal/relayengine (about 5 changed lines)
- internal/viewcli (about 20 changed lines)
- internal/farmlive (about 60 changed lines)
- internal/heddleengine (about 20 changed lines)
- cmd/lym (about 50 changed lines)
- docs (about 300 changed lines)
- pattern (about 60 changed lines)
