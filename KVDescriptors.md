This page contains list of all KV descriptors for KVScheduler that are implemented by the vpp-agent.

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

## <a name="vpp">VPP</a>

### acl

| Module | Model | Element | Subject | Depends on |
|---|---|---|---|---|
|ACL|Acl|IpAcl (L3/L4)|||
|ACL|Acl|MacIpAcl (L2)|||
|ACL|Acl|Interfaces||interface existence|

| Module | Model | Element | Subject | Depends on |
|---|---|---|---|---|
|Interfaces|Interface|-  |interface existence|-|
|Interfaces|Interface|Vrf|VRF assignment     |VRF existence|

| Module | Model | Element | Subject | Depends on |
|---|---|---|---|---|
|L2|BridgeDomain|-|bridge domain existence|-|
|L2|BridgeDomain|Interfaces|interface assignment|interface existence (name)|
|L2|FibEntry|-|fib entry existence|bridge domain existence (bridge_domain)|
|||||interface existence (bridged_virtual_interface)|
|||||interface assigned in bridge domain|
|L2|XConnect|-|xconnect existence|interface existence (transmit)
|||||interface existence (receive)

| Module | Model | Element | Subject | Depends on |
|---|---|---|---|---|
|L3|ARP|-|arp existence|interface existence
|L3|Proxy ARP|Interfaces|enable proxy arp interface(s)|interface(s) exist(s)
|L3|Route|-|route existence|interface exists

## <a name="linux">Linux</a>

| Module | Model | Element | Subject | Depends on |
|---|---|---|---|---|
|Interfaces|Interface|-  |interface existence|-|

| Module | Model | Element | Subject | Depends on |
|---|---|---|---|---|
|L3|ARP|-|arp existence|interface exists
|L3|Route|static|route with outgoing interface existence|interface exists
|||default|route exists|network is reachable by other routes
