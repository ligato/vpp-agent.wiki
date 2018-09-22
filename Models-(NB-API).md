This page lists models for northbound API with links to relevant proto files with model definitions.

- [VPP](#VPP)
- [Linux](#Linux)

## VPP

| Section | Object |
|---|---|
|[**ACL**](https://github.com/ligato/vpp-agent/blob/master/plugins/vpp/model/acl/acl.proto)|Acl|
||Acl_Rule|
||Acl_Rule_Match|
||Acl_Rule_Match_IpRule|
||Acl_Rule_Match_MacIpRule|
|[**BFD**](https://github.com/ligato/vpp-agent/blob/master/plugins/vpp/model/bfd/bfd.proto)|Session|
||Key|
||Echo Function|
|[**Interfaces**](https://github.com/ligato/vpp-agent/blob/master/plugins/vpp/model/interfaces/interfaces.proto)|Interface|
|[**IPSec**](https://github.com/ligato/vpp-agent/blob/master/plugins/vpp/model/ipsec/ipsec.proto)|TunnelInterface|
||SPD|
||SPD_Policy|
||SA|
|[**L2**](https://github.com/ligato/vpp-agent/blob/master/plugins/vpp/model/l2/l2.proto)|BridgeDomain|
||FibEntry|
||XConnectPair|
|[**L3**](https://github.com/ligato/vpp-agent/blob/master/plugins/vpp/model/l3/l3.proto)|Route|
||ArpEntry|
||ProxyArpRange|
||ProxyArpInterface|
||STNEntry|
||IPScanNeighbor|
|[**L4**](https://github.com/ligato/vpp-agent/blob/master/plugins/vpp/model/l4/l4.proto)|L4Features|
||AppNamespace|
|[**NAT**](https://github.com/ligato/vpp-agent/blob/master/plugins/vpp/model/nat/nat.proto)|Nat44Global|
||Nat44SNat|
||Nat44DNat|
|[**STN**](https://github.com/ligato/vpp-agent/blob/master/plugins/vpp/model/stn/stn.proto)|Rule|
|[**SRV6**](https://github.com/ligato/vpp-agent/blob/master/plugins/vpp/model/srv6/srv6.proto)|LocalSID|
||Policy|
||PolicySegment|
||Steering|

## Linux

| Section | Object |
|---|---|
|||