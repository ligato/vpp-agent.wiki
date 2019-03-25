Welcome to the user guide for the vpp-agent.

# Table of contents
- [Getting started with vpp-agent](#getting-started)
- [Concepts in vpp-agent](#concepts)
- [Reference guide for vpp-agent](#reference)
- [Components of vpp-agent](#components)
- [Miscellaneous](#miscellaneous)

<a name="getting-started"></a>
## Getting started
- Get the general [Overview](Overview) of the vpp-agent, what it is, what it can do and what components is it made of.
- Begin with the [Quickstart](Quickstart) guide how to download, install and run the vpp-agent. 
- [Learn how-to](Learn-how-to) use the vpp-agent for configuration.

<a name="concepts"></a>
## Concepts
- [Models](Models) - describes model concept used in the northbound API.
- [Key-value Datastore](KV-Store) - describes key-value datastore usage in vpp-agent.
- Learn more about the [VPP configuration ordering](VPP-conf-order) 
- [VPP multi-version support](VPP-multiversion) - describes what is the VPP multi-version support and how it works
- See how to use [config files](Config-files)

<a name="reference"></a>
## Reference
- Find a list of [all model keys](KeyOverview) currently supported.

<a name="components"></a>
## Components of vpp-agent
- VPP related components:
  * VPP configuration management:
    * [Access Lists](ACL-plugin)
    * [Interfaces](VPP-Interface-plugin)
    * [IPSec](IPSec-plugin)
    * [L2 plugin](L2-plugin)
    * [L3 plugin](L3-plugin)
    * [NAT plugin](NAT-plugin)
    * [Punt](Punt-plugin)
    * STN plugin
  * Collecting and exporting the VPP statistics:
    - [Telemetry](Telemetry)
- Linux configuration management plugins:
  * [Linux Interfaces](Linux-Interface-plugin)
  * [Linux L3 plugin](Linux-L3)
  * [Namespaces](Namespace-plugin)
* Northbound access:
  - [Clientv2](Clientv2)
  - [REST API](REST)
  - [GRPC](GRPC)
* Data processing & synchronization:
  - Configurator  
  - Orchestrator
  - [KV Scheduler](KVScheduler)

<a name="miscellaneous"></a>
## Miscellaneous
- The [VPP-Agent-ctl](https://github.com/ligato/vpp-agent/blob/master/cmd/vpp-agent-ctl/README.md) to test the vpp-agent with pre-prepared configuration data.
- [Examples](https://github.com/ligato/vpp-agent/blob/master/examples/README.md) for various vpp-agent features.        