## VPP compatibility

### Proposal for multi-version VPP compatibility using single agent version

The plan for multi-version VPP compatibility is to always support some version from VPP's master (one of the latest `XX.XX-rc0`) together with last two stable releases. On each new release (next one as 19.04) we would drop support for the oldest version (18.10 will be dropped next). This means single agent version will be always compatible with 3 VPP versions.

Example for agent v2.0, we would support:
- **VPP 19.04-rc0-XXX** (some commit from VPP master branch)
- **VPP 19.01** (branch `stable/1901`)
- **VPP 18.10** (branch `stable/1810`)

This should be achievable by using our northbound models together with interfaces defined in vppcalls packages as some _base_ which would not be tied to specific VPP in any way (this was mostly already true). This approach might require little bit of work on each VPP release (every 3 months), but we could avoid creating special branches tied to specific VPP versions and we would not have to cherry-pick fixes to all of such branches.

## VPP binary API support

*Legend:*
* 🔳 - not implemented
* ☑️ - partial implementation
* ✅ - complete implementation

|VPP|Binary API|VPP-Agent support|Notes|
|---|---|---|---|
 **abf** | abf.api | 🔳 - | 
 **acl** | acl.api | ☑️  aclplugin | 
 **af_packet** | af_packet.api | ☑️ ifplugin | 
 **bfd** | bfd.api | ☑️ ifplugin | 
 **bier** | bier.api | 🔳 - | 
 **bond** | bond.api | 🔳 - | 
 **cdp** | cdp.api | 🔳 - | 
 **classify** | classify.api | 🔳 - | 
 **cop** | cop.api | 🔳 - | 
 **dhcp** | dhcp.api | ☑️ ifplugin | 
 **dhcp6_pd_client_cp** | dhcp6_pd_client_cp.api | 🔳 - | 
 **dns** | dns.api | 🔳 - | 
 **dpdk** | dpdk.api | 🔳 - | 
 **feature** | feature.api | 🔳 - | 
 **flowprobe** | flowprobe.api | 🔳 - | 
 **gbp** | gbp.api | 🔳 - | 
 **geneve** | geneve.api | 🔳 - | 
 **gre** | gre.api | 🔳 - | 
 **gtpu** | gtpu.api | 🔳 - | 
 **igmp** | igmp.api | 🔳 - | 
 **interface** | interface.api | ☑️ ifplugin | 
 **ioam_cache** | ioam_cache.api | 🔳 - | 
 **ioam_export** | ioam_export.api | 🔳 - | 
 **ioam_vxlan_gpe** | ioam_vxlan_gpe.api | 🔳 - | 
 **ip** | ip.api | ☑️ ifplugin/l3plugin | 
 **ipfix_export** | ipfix_export.api | 🔳 - | 
 **ipip** | ipip.api | 🔳 - | 
 **ipsec** | ipsec.api | ☑️ ipsecplugin | 
 **ipsec_gre** | ipsec_gre.api | 🔳 - | 
 **l2** | l2.api | ☑️ l2plugin | 
 **l2e** | l2e.api | 🔳 - | 
 **l2tp** | l2tp.api | 🔳 - | 
 **lacp** | lacp.api | 🔳 - | 
 **lb** | lb.api | 🔳 - | 
 **lisp** | lisp.api | 🔳 - | 
 **lisp_gpe** | lisp_gpe.api | 🔳 - | 
 **lldp** | lldp.api | 🔳 - | 
 **map** | map.api | 🔳 - | 
 **memclnt** | memclnt.api | 🔳 - | 
 **memif** | memif.api | ☑️ ifplugin | 
 **mpls** | mpls.api | 🔳 - | 
 **nat** | nat.api | ☑️ ifplugin | 
 **netmap** | netmap.api | 🔳 - | 
 **oam** | oam.api | 🔳 - | 
 **one** | one.api | 🔳 - | 
 **p2p_ethernet** | p2p_ethernet.api | 🔳 - | 
 **pg** | pg.api | 🔳 - | 
 **policer** | policer.api | 🔳 - | 
 **pot** | pot.api | 🔳 - | 
 **pppoe** | pppoe.api | 🔳 - | 
 **punt** | punt.api | 🔳 - | 
 **qos** | qos.api | 🔳 - | 
 **rd_cp** | rd_cp.api | 🔳 - | 
 **sctp** | sctp.api | 🔳 - | 
 **session** | session.api | ☑️ l4plugin | 
 **span** | span.api | 🔳 - | 
 **sr** | sr.api | ☑️ srplugin | *introduced in v1.4*
 **sr_mpls** | sr_mpls.api | 🔳 - | 
 **stats** | stats.api | ☑️ ifplugin | 
 **stn** | stn.api | ☑️ ifplugin | 
 **tap** | tap.api | ☑️ ifplugin | 
 **tapv2** | tapv2.api | ☑️ ifplugin | 
 **tcp** | tcp.api | 🔳 - | 
 **trace** | trace.api | 🔳 - | 
 **udp** | udp.api | 🔳 - | 
 **udp_ping** | udp_ping.api | 🔳 - | 
 **vhost_user** | vhost_user.api | 🔳 - | 
 **vpe** | vpe.api | ☑️ govppmux | 
 **vxlan** | vxlan.api | 🔳 - | 
 **vxlan_gpe** | vxlan_gpe.api | ☑️ ifplugin | 
 **vxlan_gpe_ioam_export** | vxlan_gpe_ioam_export.api | 🔳 - | 
