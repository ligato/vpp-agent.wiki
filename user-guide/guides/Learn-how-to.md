This page describes how to use the VPP-Agent

- [Set up your environment](#suye)
  - [Get the Docker image](#gtdimage)
  - [Build local image](#blimage)
  - [Start the image](#startimage)
  - [Build the Agent and VPP without image](#noimage)
- [Start the VPP and the Agent](#svppagent)
  - [Connect Agent to the KVDB](#cakvdb)
  - [How to use multiple Agents](#htuma)
- [Make your first configuration](#myfc)

# <a name="suye">Set up your environment</a>

Options are to get prepared docker image, build the image localy or build the VPP-Agent with the VPP locally without image. 

## <a name="gtdimage">Get the Docker image</a>

The image exists in two versions, for production and for development (which can be also used for debugging). Production image is a lightweight version of the development image.

Supported architectures:
* AMD64 (a.k.a. x86_64)
* ARM64 (a.k.a. aarch64) - [see documentation for ARM](https://github.com/ligato/vpp-agent/blob/master/docs/arm64/README.md)

**What is included in the production image:**
- binaries for the VPP-Agent with default config files and the VPP-Agent-ctl
- installation of the compatible VPP

Get from docker hub: `docker pull ligato/vpp-agent`

**What is included in the development image:**
- VPP-Agent with default config files including source code
- compatible VPP installation including source code and build artifacts
- development environment with all requirements to build the VPP-Agent and the VPP
- tools needed to generate code (proto models, binary APIs)
- the VPP-Agent-ctl

Get from docker hub: `docker pull ligato/dev-vpp-agent`

### <a name="blimage">Build local image</a>

1. Clone the Agent repository:

```
git clone https://github.com/ligato/vpp-agent.git
```

2. Navigate to the [docker](https://github.com/ligato/vpp-agent/tree/master/docker) directory. Inside, choose whether the production or the development image should be build. Both directories contain `build.sh` script with automatic build process. The development image builds image using `dev_vpp-agent` image, production image is build with files taken from the `vpp-agent` image.

The script also recognizes the architecture. The correct VPP code source and commit ID is taken from the [vpp.env](https://github.com/ligato/vpp-agent/blob/master/vpp.env) file (inside the Agent repository).

**Image in debug mode**

The development image can be build in the `DEBUG` mode, instead of the release mode. 

```
$ VPP_DEBUG_DEB=y ./build.sh
```

Although, this only builds the image with debug mode support. Use `RUN_VPP_DEBUG=y` to start the image in the debug mode.

The image can be shrank with script `./shrink.sh`, which creates a new image with removed installation files (which decreases its size). To execute this procedure successfully, docker version 1.13 or newer is required.

### <a name="startimage">Start the image</a>

Execution command to start the agent:

```
sudo docker run -it --name vpp_agent --privileged --rm prod_vpp_agent bash
```

Note that the Agent is executed in `priviliged` mode. Several Agent operations (like Linux namespace handling) require permissions on target host instance. Running in non-privileged mode may cause Agent fail to start (more information //TODO add link to linux plugin turn off guide)

Open another terminal:
```
sudo docker exec -it vpp_agent bash
```

The Agent and the VPP are started automatically by default. 

Image-specific environment variables available (assign with `docker -e` on image start):
- `OMIT_AGENT` - do not start the Agent together with the Image
- `RETAIN_SUPERVISOR` - unexpected Agent or VPP shutdown causes the supervisor to quit. This setting prevents that.

### <a name="noimage">Build the Agent and VPP without image</a>

Another alternative is to build the VPP and the Agent directly (without image). This option is not recommended for anything else but development or testing. Start with getting the Agent code with `git clone https://github.com/ligato/vpp-agent.git` 

**Build VPP**

The VPP should be built first in order to provide required libraries to the host OS.

1. Clone the VPP code and checkout to the defined commit. Use the `vpp.env` as a source (in the Agent repo root). Building different VPP commit/version can cause Agent to fail to start because of the incompatibility.

2. Use following commands to build the VPP:

```bash
make install-dep 
make dpdk-install-dev
make build-release 
make pkg-deb
```

Then in the `build-root` directory unpack `*.deb` package files with `dpkg -i`

**Build the Agent**

1. Go to the vpp-agent root directory, and use `make-build`. The binary file is available in `vpp-agent/cmd/vpp-agent`.

2. Start the VPP and verify the Agent can connect to it.

# <a name="svppagent">Start the VPP and the Agent</a> 

**Note:** The agent will terminate if unable to connect to the VPP, a database or the Kafka message server (if required by the config file). 

**Start the VPP**:  
```
vpp unix { interactive } dpdk { no-pci }
```

Start the VPP lite (no DPDK)
```
vpp unix { interactive } plugins { plugin dpdk_plugin.so { disable } }
```

Another startup flags are required using certain Agent features:

For the full functionality of the NAT plugin: 
```
nat {
  endpoint-dependent
}
```

VPP socket definition for the Punt plugin:
```
punt {
  socket /tmp/socket/punt
}
```

Support for VPP stats (reports by the interface plugin, etc.)
```
statseg {
  default
}
```

**Start the agent**

Run:

```
vpp-agent
```

To enable certain features (database connection, messaging), Agent requires static configuration files, referred as `.conf`. Majority of plugins support .conf files. While some plugins cannot be loaded without it even if defined as part of the agent plugin set(for example Kafka), some of them use default value, thus .conf files can be used to modify certain plugin behavior.

Read more about the vpp-agent start-up configuration. // TODO add link 

### <a name="cakvdb">Connect Agent to the KVDB<a>

In order to provide configuration from any KVDB (key-value data base), the agent needs to know how to connect to the desired instance. The connection information (IP address, port) is provided via the particular .conf file. Every KVDB plugin defines its own config file. 

//TODO add link to list of supported kvdb plugins

**Example with the ETCD:**

The ETCD server can be run in its own container on a local host as follows:
```
sudo docker run -p 2379:2379 --name etcd --rm \
    quay.io/coreos/etcd:v3.1.0 /usr/local/bin/etcd \
    -advertise-client-urls http://0.0.0.0:2379 \
    -listen-client-urls http://0.0.0.0:2379
```
In the default docker environment, the ETCD server will be available on the IP `172.17.0.1` on port `2379`. Start the agent with ETCD plugin flag `--etcd-config` and provide a config file - default configuration is:

```
insecure-transport: true
dial-timeout: 1000000000
endpoints: 
 - "172.17.0.1:2379"
```

**Example with Kafka:**

Start the Kafka server in separate container:
```
sudo docker run -p 2181:2181 -p 9092:9092 --name kafka --rm \
 --env ADVERTISED_HOST=172.17.0.1 --env ADVERTISED_PORT=9092 spotify/kafka
```

Prepare .conf file as follows:
```
addrs:
 - "172.17.0.1:9092"
```

Start the Agent with the `--kafka-conf` flag. 

The default directory for configuration files is `/opt/vpp-agent/dev/`. To start the Agent with both config files, use:
```
vpp-agent --etcd-config=/opt/vpp-agent/dev/etcd.conf --kafka-config=/opt/vpp-agent/dev/kafka.conf
```

### <a name="htuma">How to use multiple Agents<a>

**1. Microservice label**

Currently, single Agent instance can serve single VPP instance, while multiple agents can use the same KVDB store. Agent instances (analogy to microservices) are distinguished with microservice label. The label is a part of the KVDB key to make clear which part of configuration belongs to which agent, since every agent watches only to keys with its own microservice label. 

The default microservice label is `vpp1`, it can be changed with environment variable `MICROSERVICE_LABEL`, or via `-microservice-label` flag.

It is possible to use the same label for multiple agents to "broadcast" identical configuration, however this approach is in general not recommended.

**2. Shared memory prefix**

Running multiple VPPs on the same host requires different shared memory prefix (SHM) to distinguish communication sockets for given VPP instances. In order to connect the Agent to the VPP with custom socket, correct SHM has to be provided to the GoVPP mux plugin (see [plugin's readme](https://github.com/ligato/vpp-agent/blob/master/plugins/govppmux/README.md))
 
# <a name="myfc">Make your first configuration<a> 

**Put the configuration to the KVDB:**

Store value following given model with proper key to the KVDB.

The easiest way how to start testing VPP agent is to use [VPP-Agent-ctl](https://github.com/ligato/vpp-agent/blob/master/cmd/vpp-agent-ctl/README.md), which helps with storing pre-defined key-value entries to the ETCD, or with any other configuration. Information about keys and data structures can be found in the documentation for respective plugin, which can be found in the [user guide main page](../User-Guide).

**Use clientv2**

Package [clientv2](https://github.com/ligato/vpp-agent/blob/master/clientv2/README.md) contains API definition for every supported configuration item and can be used to pass data without external data base.



   











