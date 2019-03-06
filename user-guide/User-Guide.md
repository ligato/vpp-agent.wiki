Welcome to the vpp-agent user guide.

## The vpp-agent basics
- Get the general [overview](Overview) of to learn what the vpp-agent is, what it can do and what components is it made of.
- Begin with the [quickstart guide](Quickstart) how to download, install and run the vpp-agent. 
- [Learn more about how to](Learn-how-to) prepare the environment for the vpp-agent and how to use it for the configuration.
- A [list of all keys](KeyOverview) supported

## The vpp-agent concepts
- The plugin lifecycle.
- [Key-value datastore](KV-Store).

## Plugins and components
- The vpp-agent plugins managing the VPP configuration:
  * [Access Lists](ACL-plugin)
  * [Interfaces](VPP-Interface-plugin)
  * [IPSec](IPSec-plugin)
  * [L2 plugin](L2-plugin)
  * [L3 plugin](L3-plugin)
  * [NAT plugin](NAT-plugin)
  * [Punt](Punt-plugin)
  * STN plugin
- Plugins managing the Linux configuration:
  * [Linux Interfaces](Linux-Interface-plugin)
  * [Linux L3 plugin](Linux-L3)
  * [Namespaces](Namespace-plugin)
- Other vpp-agent plugins:
  * Providing northbound access:
    - [Clientv2](Clientv2)
    - [REST API](REST)
    - [GRPC](GRPC)
  * Managing the data flow and synchronization:
    - Configurator  
    - Orchestrator
    - [KV Scheduler](KVScheduler)
      * [Implement your own KV Descriptor](Implementing-your-own-KVDescriptor) // more fitting to the development guide
  * Providing the VPP connection:
    - [GoVPP mux](Govppmux)
  * Collecting and exporting the VPP statistics:
    - [Telemetry](Telemetry)

## Utilities and examples    
- The [VPP-Agent-ctl](https://github.com/ligato/vpp-agent/blob/master/cmd/vpp-agent-ctl/README.md) to test the vpp-agent with pre-prepared configuration data.
- [Examples](https://github.com/ligato/vpp-agent/blob/master/examples/README.md) for various vpp-agent features.        