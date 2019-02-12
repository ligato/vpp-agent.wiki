# VPP-Agent overview

This page is an overview for the VPP-Agent

The VPP Agent is a control/management plane for VPP based cloud-native virtual network functions (VNFs). The VPP Agent is built on the cloud-native infrastructure platform (CN-Infra). The VPP-Agent is implemented in Go.

#### What can it do?

The most notable list of VPP-Agent features:

* Manage VPP platform

* Manage related Linux configuration 

* Dependency handling between configuration items

* Failover synchronization mechanism (resync)

* Gather statistics from the VPP

* User-friendly northbound API

* Transaction-based logging

Related features provided by the CN-Infra platform:

* Plugin-based (build agent with components you need)

* Connection to various types of external databases

* Accessibility via REST or GRPC

* Health check for plugins and other components (database, VPP, ...)

* Messaging (Kafka)

#### VPP configuration and management

Setup of the VPP via CLI or using the VAT console (which is expected to be deprecated soon) is not always convenient. VPP CLI commands reflect binary API calls which have several disadvantages, mostly the fact that they have to be called in the specific order (because some configuration items might depend on others). Other things are that the single command often configures only a part of the configuration item (for example the interface has to be created in one call, set as 'up' in another, the IP address has to be assigned separately, etc.). 

The VPP-Agent solves these problems defining easy-to-read proto-defined API on one side, and advanced dependency-solving mechanism on the other. Items, which are often referenced use logical names (instead of generated indexes) to ensure better readability and more convenient setup. For example, interfaces can be already referenced before they are even created. The VPP-Agent configures what is possible (like empty bridge domains, ACLs which are not attached) or caches the configuration. When the desired interface or any other item appears, all pending data are set. Dependencies between VPP-related config and the VPP Linux-based host OS can be also managed. 

The ability to read existing VPP configuration is also present. Data read is used for status reporting, but more importantly for resynchronization.

#### Resync

The resync is a VPP-Agent feature ensuring consistency between provided configuration, and the actual VPP state. Automatic resync fetches data from the persistent data store and reflects them on the VPP. Synchronization is also performed against Linux host. 

#### Plugins

The agent is plugin-based. It allows building simple agents performing only elementary tasks, or universal solutions with a wide variety of plugins. Several plugins can be also set up or modified on startup with a particular configuration file. The plugin definition is standardized in the agent, so it can be easily extended with a custom user-defined plugin and started with other custom or pre-defined plugins in order to fit user's needs. 
// TODO link to list of pre-defined plugins
  
### What it cannot do

* The VPP-Agent is pure management plane - it provides configuring and monitoring services. It does not decide what to do with packets arriving at any of the VPP interfaces and does not change any of the configuration parameters (routes, FIBs) based on the actual VPP state.


   



