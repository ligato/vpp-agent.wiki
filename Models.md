## VPP

### Models

| Section | Object |
|---|---|
|ACL|Acl|
||Acl_Rule|
||Acl_Rule_Match|
||Acl_Rule_Match_IpRule|
||Acl_Rule_Match_MacIpRule|
|BFD|Session|
||Key|
|Interfaces|Interface|
|IPSec|TunnelInterface|
||SPD|
||SPD_Policy|
||SA|
|L2|BridgeDomain|
||FibEntry|
||XConnectPair|
|L3|Route|
||ArpEntry|
||ProxyArpRange|
||ProxyArpInterface|
||STNEntry|
||IPScanNeighbor|
|L4|L4Features|
||AppNamespace|
|NAT|Nat44Global|
||Nat44SNat|
||Nat44DNat|
|STN|Rule|
|SRV6|LocalSID|
||Policy|
||PolicySegment|
||Steering|

### Dependencies

| Section | Object | Element | Subject | Depends on |
|---|---|---|---|---|
|Interfaces|Interface|-  |interface existence|-|
|Interfaces|Interface|Vrf|VRF assignment     |VRF existence|
|L2|BridgeDomain|-|bridge domain existence|-|
|L2|BridgeDomain|Interfaces|interface assignment|interface existence (name)|
|L2|FibEntry|-|fib entry existence|bridge domain existence (bridge_domain)|
|||||interface existence (bridged_virtual_interface)|

## Linux

| Section | Object | Element | Subject | Depends on |
|---|---|---|---|---|
|Interfaces|Interface|-  |interface existence|-|
