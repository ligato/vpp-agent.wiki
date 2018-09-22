This page lists models for northbound API with links to relevant proto files with model definitions.

- [**VPP**](#vpp)
  - [ACL](https://github.com/ligato/vpp-agent/blob/master/plugins/vpp/model/acl/acl.proto)
  - [BFD](https://github.com/ligato/vpp-agent/blob/master/plugins/vpp/model/bfd/bfd.proto)
  - [Interfaces](https://github.com/ligato/vpp-agent/blob/master/plugins/vpp/model/interfaces/interfaces.proto)
  - [IPSec](https://github.com/ligato/vpp-agent/blob/master/plugins/vpp/model/ipsec/ipsec.proto)
  - [L2](https://github.com/ligato/vpp-agent/blob/master/plugins/vpp/model/l2/l2.proto)
  - [L3](https://github.com/ligato/vpp-agent/blob/master/plugins/vpp/model/l3/l3.proto)
  - [L4](https://github.com/ligato/vpp-agent/blob/master/plugins/vpp/model/l4/l4.proto)
  - [NAT](https://github.com/ligato/vpp-agent/blob/master/plugins/vpp/model/nat/nat.proto)
  - [STN](https://github.com/ligato/vpp-agent/blob/master/plugins/vpp/model/stn/stn.proto)
  - [SRV6](https://github.com/ligato/vpp-agent/blob/master/plugins/vpp/model/srv6/srv6.proto)
- [Linux](#linux)
  - Interfaces
  - L3

## VPP

| Package | Model |
|---|---|
|**ACL**|Acl|
||Acl_Rule|
||Acl_Rule_Match|
||Acl_Rule_Match_IpRule|
||Acl_Rule_Match_MacIpRule|
|||
|**BFD**|Session|
||Key|
||Echo Function|
|||
|**Interfaces**|Interface|
|||
|**IPSec**|TunnelInterface|
||SPD|
||SPD_Policy|
||SA|
|||
|**L2**|BridgeDomain|
||FibEntry|
||XConnectPair|
|||
|**L3**|Route|
||ArpEntry|
||ProxyArpRange|
||ProxyArpInterface|
||STNEntry|
||IPScanNeighbor|
|||
|**L4**|L4Features|
||AppNamespace|
|||
|**NAT**|Nat44Global|
||Nat44SNat|
||Nat44DNat|
|||
|**STN**|Rule|
|||
|**SRV6**|LocalSID|
||Policy|
||PolicySegment|
||Steering|

## Linux

| Package | Model |
|---|---|
|||