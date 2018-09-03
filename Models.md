## VPP

### Models

| Section | Object |
|---|---|
|ACL ([proto](https://github.com/ligato/vpp-agent/blob/master/plugins/vpp/model/acl/acl.proto))|Acl|
||Acl_Rule|
||Acl_Rule_Match|
||Acl_Rule_Match_IpRule|
||Acl_Rule_Match_MacIpRule|
|BFD ([proto](https://github.com/ligato/vpp-agent/blob/master/plugins/vpp/model/bfd/bfd.proto))|Session|
||Key|
||Echo Function|
|Interfaces ([proto](https://github.com/ligato/vpp-agent/blob/master/plugins/vpp/model/interfaces/interfaces.proto))|Interface|
|IPSec ([proto](https://github.com/ligato/vpp-agent/blob/master/plugins/vpp/model/ipsec/ipsec.proto))|TunnelInterface|
||SPD|
||SPD_Policy|
||SA|
|L2 ([proto](https://github.com/ligato/vpp-agent/blob/master/plugins/vpp/model/l2/l2.proto))|BridgeDomain|
||FibEntry|
||XConnectPair|
|L3 ([proto](https://github.com/ligato/vpp-agent/blob/master/plugins/vpp/model/l3/l3.proto))|Route|
||ArpEntry|
||ProxyArpRange|
||ProxyArpInterface|
||STNEntry|
||IPScanNeighbor|
|L4 ([proto](https://github.com/ligato/vpp-agent/blob/master/plugins/vpp/model/l4/l4.proto))|L4Features|
||AppNamespace|
|NAT ([proto](https://github.com/ligato/vpp-agent/blob/master/plugins/vpp/model/nat/nat.proto))|Nat44Global|
||Nat44SNat|
||Nat44DNat|
|STN ([proto](https://github.com/ligato/vpp-agent/blob/master/plugins/vpp/model/stn/stn.proto))|Rule|
|SRV6 ([proto](https://github.com/ligato/vpp-agent/blob/master/plugins/vpp/model/srv6/srv6.proto))|LocalSID|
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
|||||interface assigned in bridge domain|
|L2|XConnect|-|xconnect existence|interface existence (transmit)
|||||interface existence (receive)
|L3|ARP|-|arp existence|interface existence
|L3|Proxy ARP|Interfaces|enable proxy arp interface(s)|interface(s) exist(s)
|L3|Route|-|route existence|interface exists
|L4|App namespace|-|app ns existence|L4 features enabled
|||||interface exists



## Linux

| Section | Object | Element | Subject | Depends on |
|---|---|---|---|---|
|Interfaces|Interface|-  |interface existence|-|
|L3|ARP|-|arp existence|interface exists
|L3|Route|static|route with outgoing interface existence|interface exists
|||default|route exists|network is reachable by other routes
