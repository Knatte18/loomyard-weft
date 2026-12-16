---
round: 2
entries:
  - key: sampler-land-key-literal-repeated
    status: closed
    finding: F24
    reason: "43c5a4a13 declares samplerengine.LandKey in config.go, used as the Categories key in ConfigSpec and in samplerSettingLookup in loomcli/samplerwiring.go; the yaml tag stays; both packages build."
  - key: standing-stands-test-stands-in-for-fabricengine
    status: closed
    finding: F25
    reason: "9bd7a2fd5 deletes TestStanding_Stands from head_test.go and drives Standing.Stands over the real HubStanding origin read in TestFile, with scriptedHeads for Heads only, the listed rows, and an unreadable origin via a second CopyHub with a set-url to a missing path; reviewtask vets clean."
---
