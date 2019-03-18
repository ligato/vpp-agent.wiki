Existing articles:

## Vpp-agent wiki:
- [Developmeng guide](development-guide/Development-Guide.md) - basic information about PR and protobuf, can be used it looks more like contribution guide - should be moved to ligato.io
- [KVDescriptors](kv-descriptors/KVDescriptors.md) - incomplete list of all descriptors in the vpp-agent
- [Realease notes](release-notes/Release-Notes.md)

- [Robot test guide](testing/articles/Robot-Tests-Guide.md) - this does not contain much explanation, so it can be considered a developer how-to guide, thus left on the wiki
- [Robot tests locally](testing/articles/Tests-Locally.md) - the user guide for robot tests
- [Unit tests](testing/articles/Unit-Tests.md) - unit test report, perhaps it could be useful to update it and keep on the wiki
- [GRPC tutorial](tutorials/articles/GRPC-tutorial.md) - tutorial for the GRPC should be moved to ligato.io and adjusted, so it can keep in line with other tutorials

- Plugin documentation ([ACL](user-guide/articles/ACL-plugin.md) for example), exists for ACL, Interfaces, IPSec, L2 plguin, L3 plugin, NAT plugin, Punt, Linux interfaces, Linux L3, Namespace plugin. All of them follow the same format:
            - Whay is it used for
            - Model some specific model features
            - Key, example Json
            - REST url
            - Code snippet for GRPC
            - Related VPP CLI commands
 Perhaps this should be somehow logically merged and split into several articles, like page for all the keys + models (we already have it), another page for REST urls, etc. 
 
- [Clientv2](user-guide/articles/Clientv2.md) (ligato.io?)
- [FAQ](user-guide/articles/FAQ.md), should stay on wiki
- [Govppmux](user-guide/articles/Govppmux.md) - some explanation and example
- [Implementing KV Descriptor](user-guide/articles/Implementing-your-own-KVDescriptor.md) - this is more like explanation, should be only in the ligato.io
- [Key Overview](user-guide/articles/KeyOverview.md) - overview of all keys, perhaps we should keep it at the wiki page
- [KV store](user-guide/articles/KV-Store.md) - incomplete list of all supported KV with code examples
- [KVScheduler](user-guide/articles/KVScheduler.md) 
- [Learn-how-to](user-guide/articles/Learn-how-to.md) - a guide about how to prepare the environment, get image and start the agent - this can be easily turned into some user-related explanation, since the how-to guide already exists
- [Models](user-guide/articles/Models.md) - article about models, should be expanded
- [Overview](user-guide/articles/Overview.md) - vpp-agent overview
- [Quickstart](user-guide/articles/Quickstart.md) - this should be used as the first article in user how to guide
- [REST](user-guide/articles/REST.md) - how to use rest with the agent
- [Telemetry](user-guide/articles/Telemetry.md)
- [VPP-cli commands](vpp-related/articles/VPP-CLI-Commands.md) - a list of vpp-cli commands, this should be written in a better way
- [VPP-compatibility](vpp-related/articles/VPP-Compatibility.md) - this should be left on the wiki page and regularly updated
- [TODO](TODO.md) - not sure whether we need this, this should be turned to some backlog tasks if still valid

## vpp-agent docs
- [Architecture](https://github.com/ligato/vpp-agent/blob/master/docs/Architecture.md) perhaps new images
- [Deployment](https://github.com/ligato/vpp-agent/blob/master/docs/Deployment.md) 
- [Design](https://github.com/ligato/vpp-agent/blob/master/docs/Design.md)
- ARM articles [docker images](https://github.com/ligato/vpp-agent/blob/master/docs/arm64/docker_images.md), [etcd](https://github.com/ligato/vpp-agent/blob/master/docs/arm64/etcd.md) and [kafka](https://github.com/ligato/vpp-agent/blob/master/docs/arm64/kafka.md)
- A lot of [KV-scheduler](https://github.com/ligato/vpp-agent/tree/master/docs/kvscheduler) articles
- [KV-scheduler tutorial](https://github.com/ligato/vpp-agent/blob/master/docs/tutorials/05_kv-scheduler.md) as a continuation of cn-infra tutorials
- [Custom vpp-agent](https://github.com/ligato/vpp-agent/blob/master/docs/tutorials/101_custom-vppagent.md) tutorial with example link, but without content

## vpp-agent readmes in the repo
- [Clientv2](https://github.com/ligato/vpp-agent/blob/master/clientv2/README.md) readme (the same as wiki article)
- [Executables](https://github.com/ligato/vpp-agent/blob/master/cmd/README.md)
- [vpp-agent-ctl](https://github.com/ligato/vpp-agent/blob/master/cmd/vpp-agent-ctl/README.md)
- [Dev](https://github.com/ligato/vpp-agent/blob/master/docker/dev/README.md) and [Prod](https://github.com/ligato/vpp-agent/blob/master/docker/prod/README.md) docker readme       
- Example readmes:
        - [General](https://github.com/ligato/vpp-agent/blob/master/examples/README.md)
        - [GRPC notifications](https://github.com/ligato/vpp-agent/blob/master/examples/grpc_vpp/notifications/README.md)
        - [GRPC remote](https://github.com/ligato/vpp-agent/blob/master/examples/grpc_vpp/remote_client/README.md)
        - [KV scheduler mock plugins](https://github.com/ligato/vpp-agent/blob/master/examples/kvscheduler/mock_plugins/README.md)
        - [Tutorials](https://github.com/ligato/vpp-agent/tree/master/examples/tutorials) - just reference
- [Dev](https://github.com/ligato/vpp-agent/blob/master/k8s/dev-setup/README.md) and Perf(https://github.com/ligato/vpp-agent/blob/master/k8s/perf-demo/README.md) k8s 
- [Name to index](https://github.com/ligato/vpp-agent/blob/master/pkg/idxvpp/README.md)
- [Govppmux](https://github.com/ligato/vpp-agent/blob/master/plugins/govppmux/README.md) readme (same as in the wiki page) 
- [REST](https://github.com/ligato/vpp-agent/blob/master/plugins/restapi/README.md) readme
- [Telemetry](https://github.com/ligato/vpp-agent/blob/master/plugins/telemetry/README.md) 
- [VPP IPSec](https://github.com/ligato/vpp-agent/blob/master/plugins/vpp/ipsecplugin/README.md) readme
- [Punt plugin readme](https://github.com/ligato/vpp-agent/blob/master/plugins/vpp/puntplugin/README.md)
- [VPP agent startup analysis](https://github.com/ligato/vpp-agent/blob/master/tests/perf/README.md)

## cn-infra wiki
- [Agent plugin lookup](https://github.com/ligato/cn-infra/wiki/Agent-Plugin-Lookup)
- [Refactoring flavors](https://github.com/ligato/cn-infra/wiki/Refactoring-flavors) - perhaps this is not needed anymore

## cn-infra docks
- [Guidelines](https://github.com/ligato/cn-infra/tree/master/docs/guidelines) a lot of articles, should be reviewed for duplicated information
- [CNF](https://github.com/ligato/cn-infra/blob/master/docs/readmes/cn_virtual_function.md)
- [Tutorials](https://github.com/ligato/cn-infra/tree/master/docs/tutorials)

## cn-infra readmes
- [Agent](https://github.com/ligato/cn-infra/blob/master/agent/README.md)
- [Datasync](https://github.com/ligato/cn-infra/blob/master/datasync/README.md)
- [db](https://github.com/ligato/cn-infra/blob/master/db/README.md) package
  - [SQL](https://github.com/ligato/cn-infra/blob/master/db/sql/README.md)
    - [Cassandra](https://github.com/ligato/cn-infra/blob/master/db/sql/cassandra/README.md)
  - [Keyval](https://github.com/ligato/cn-infra/blob/master/db/keyval/README.md)
    - [Consul](https://github.com/ligato/cn-infra/blob/master/db/keyval/consul/README.md)
    - [ETCD](https://github.com/ligato/cn-infra/blob/master/db/keyval/etcd/README.md)
    - [FileDB](https://github.com/ligato/cn-infra/blob/master/db/keyval/filedb/README.md)
    - [Redis](https://github.com/ligato/cn-infra/blob/master/db/keyval/redis/README.md)
    - no readme for boltdb
- cn-infra image [readme](https://github.com/ligato/cn-infra/blob/master/docker/dev_cn_infra/README.md)
- examples [overview](https://github.com/ligato/cn-infra/tree/master/examples) - many examples have its own readme, but not all
- [statuscheck](https://github.com/ligato/cn-infra/blob/master/health/statuscheck/README.md)
- [idxmap](https://github.com/ligato/cn-infra/blob/master/idxmap/README.md)
- logging

// not completed yet
    
      
       
