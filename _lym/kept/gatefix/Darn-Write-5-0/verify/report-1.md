The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/peer-lan-and-relay/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/lymnet/farmwire.TestDecodePairing/FieldNames:
pairing_test.go:221: PeerVerdict JSON field names = ["refusal,omitempty" "farm,omitempty" "relay,omitempty"]; want ["refusal,omitempty" "farm,omitempty"]
pairing_test.go:221: PeerLink JSON field names = ["release_running" "release_refused" "release_key" "mail,omitempty" "farms,omitempty" "relayed,omitempty"]; want ["release_running" "release_refused" "release_key" "mail,omitempty" "farms,omitempty"]

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
