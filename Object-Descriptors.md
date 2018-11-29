This page contains list of all object descriptors that are supported by vpp-agent.

Modules:
- [VPP](#vpp)
  - interfaces
  - acl
  - l2
  - l3
  - ipsec
  - nat
- [Linux](#linux)
  - interfaces
  - l3
  - namespace

## VPP

| Package | Model | Element | Subject | Depends on |
|---|---|---|---|---|
|ACL|Acl|IpAcl (L3/L4)|||
|ACL|Acl|MacIpAcl (L2)|||
|ACL|Acl|Interfaces||interface existence|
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

| Package | Model | Element | Subject | Depends on |
|---|---|---|---|---|
|Interfaces|Interface|-  |interface existence|-|
|L3|ARP|-|arp existence|interface exists
|L3|Route|static|route with outgoing interface existence|interface exists
|||default|route exists|network is reachable by other routes
