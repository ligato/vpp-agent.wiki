# Intro

Agentctl is a command line client to manage not only vpp-agent, but any agent built with Ligato framework.

https://docs.ligato.io/en/latest/tools/agentctl

## Preview
// TBD

## Usage

To use pre-built version of agentctl, you can use official docker image `ligato/vpp-agent:dev` (`:latest` tag will be available in the next release 2.3.0). 

```
➤ docker run --rm -it ligato/vpp-agent:dev agentctl
     ___                    __  ________  __
    /   | ____ ____  ____  / /_/ ____/ /_/ /
   / /| |/ __ '/ _ \/ __ \/ __/ /   / __/ / 
  / ___ / /_/ /  __/ / / / /_/ /___/ /_/ /  
 /_/  |_\__, /\___/_/ /_/\__/\____/\__/_/   
       /____/

Usage:
  agentctl [OPTIONS] COMMAND

Commands:
  dump        Dump running state
  generate    Generate config samples
  help        Help about any command
  import      Import config data from file
  kvdb        Manage agent data in KVDB
  log         Manage agent logging
  model       Manage known models
  status      Retrieve agent status
  vpp         Manage VPP instance

Options:
  -D, --debug                    Enable debug mode
  -e, --etcd-endpoints strings   Etcd endpoints to connect to, default from ETCD_ENDPOINTS env var (default [127.0.0.1:2379])
      --grpc-port string         gRPC server port (default "9111")
  -h, --help                     help for agentctl
  -H, --host string              Address on which agent is reachable, default from AGENT_HOST env var (default "127.0.0.1")
      --http-port string         HTTP server port (default "9191")
      --service-label string     Service label for specific agent instance, default from MICROSERVICE_LABEL env var
      --version                  version for agentctl

Run "agentctl COMMAND --help" for more information about a command.
```

The agentctl can also be built using make target `make agentctl`.

## Setup

The agentctl currently uses various NB access provided by Ligato agents:
- Agent host instance running on `127.0.0.1` (use option `-H`/`--host` or env var `AGENT_HOST` to change this)
- GRPC running on port `9111` by default (use option `--grpc-port` to change this)
- REST running on port `9191` by default (use option `--http-port` to change this)
- ETCD datastore used by the agent on `127.0.0.1:2379 `by default (use option `--etcd-endpoints` or env var `ETCD_ENDPOINTS` to change this)

The option `-H`/`--host` is used for both GRPC and REST access.

## Examples

### Status

This command retrieves agent current status from the scheduler and lists all the key-values inside the agent, including derived keys.

```
➤ agentctl status
MODEL                    NAME                                            STATE      DETAILS   LAST OP   ERROR     
vpp.nat.nat44-global                                                     obtained                                 
vpp.interfaces           UNTAGGED-local0                                 obtained                                 
vpp.ipscanneigh-global                                                   obtained                                 
vpp.proxyarp-global                                                      obtained                                 
vpp.route                vrf/0/dst/0.0.0.0/0/gw/0.0.0.0                  obtained                                 
vpp.route                vrf/0/dst/0.0.0.0/32/gw/0.0.0.0                 obtained                                 
vpp.route                vrf/0/dst/224.0.0.0/4/gw/0.0.0.0                obtained                                 
vpp.route                vrf/0/dst/240.0.0.0/4/gw/0.0.0.0                obtained                                 
vpp.route                vrf/0/dst/255.255.255.255/32/gw/0.0.0.0         obtained                                 
vpp.route                vrf/0/dst/::/0/gw/::                            obtained                                 
vpp.route                vrf/0/dst/fe80::/10/gw/::                       obtained                                 
vpp.vrf-table            id/0/protocol/IPV4                              obtained                                 
vpp.vrf-table            id/0/protocol/IPV6                              obtained                                 
                         linux/interface/host-name/eth0                  obtained                                 
                         linux/interface/host-name/lo                    obtained                                 
                         linux/microservice/agent1                       obtained                                 
                         linux/microservice/myagent                      obtained                                 
                         vpp/interface/UNTAGGED-local0/link-state/DOWN   obtained    
```


