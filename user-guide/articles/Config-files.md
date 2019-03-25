# Plugin configuration files

There are many Ligato plugins which may require (or support) providing of an external information in order to have proper behavior. The good example are database connector plugins like ETCD. By default, the plugin tries a default IP address and port to connect to the running database instance. If we want to connect to a different IP address or any custom port, we need to pass this information to the plugin. For that purpose, vpp-agent plugins support configuration files. 
The plugin configuration file (or just config-file) is a short yaml-formatted file with fields, which can statically modify the initial plugin setup and change some aspects of its behavior. The implementation allows every plugin to define its own fields in the config-file.

## Plugin definition of the config-file

The configuration file is passed to the plugin via the vpp-agent flags. Using the command `vpp-agent -h` can be shown the list of all plugins supporting any static config and can be set simply via the flag command:

```bash
vpp-agent -etcd-config=/opt/vpp-agent/dev/etcd.conf
```

Other option is to set related environment variable:
```bash
export ETCD_CONFIG=/opt/vpp-agent/dev/etcd.conf
```

The provided config follows YAML syntax and is un-marshaled to defined `Config` go structure. All fields are then processed, usually in the plugin `Init()`. It is a good practice to always use default values in case the configuration file (or its part) is not provided, so the plugin can be successfully started even without it. The config-file (yaml) representation:
```bash
db-path: /tmp/bolt.db
file-mode: 0654
```

It is important to mention that if the config-file is once provided, it is expected from the plugin to actually perform the task it is designed for successfully. For example, if the Kafka plugin is started but the Kafka server is not accessible, the plugin is disabled by default (it does not try default configuration). However, if the config-file is provided to the Kafka plugin, the server is expected to run, otherwise the vpp-agent will ends up with an error. 

Every plugin supporting configuration file defines its content as a separate structure. For example, here is the definition of the BoltDB config-file:
```go
type Config struct {
	DbPath      string        `json:"db-path"`
	FileMode    os.FileMode   `json:"file-mode"`
	LockTimeout time.Duration `json:"lock-timeout"`
}
```

As you can see, the config file can contain multiple fields of various types together with the struct tag. Lists and maps are also allowed. In the config, not all fields must be set to value if provided to the vpp-agent - empty fields are set to default values or handled as not set (depends on the plugin implementation). 

## List of supported flags by plugin:

Description of all flags currently supported in the vpp-agent:

- [BoldDB](#boltdb)
- [Common](#common)
- [Consul](#consul)
- [Crypto-data plugin](#crypto)
- [ETCD](#etcd)
- [FilesystemDB](#filesystem)
- [GoVPPMux plugin](#govppmux)
- [GRPC plugin](#grpc)
- [HTTP plugin](#http)
- [Kafka plugin](#kafka)
- [KV Scheduler](#scheduler)
- [Linux plugin](#linux)
- [Linux IP tables](#iptables)
- [Linux L3 plugin](#linuxl3)
- [Linux namespace plugin](#linuxns)
- [Logging](#logging)
- [Microservice lable](#mslabel)
- [Process manager](#pmplugin)
- [Redis](#redis)
- [Telemetry](#telemetry)
- [VPP interface plugin](#ifplugin)

#### <a name="boltdb">BoltDB plugin</a>

```bash
-bolt-config= 
```

Connects BoltDB plugin with the BoldDB.

- `db-path`: Is a path to the bolt `.db` file.
- `file-mode`: The field sets permission of the bold DB file using standard three or four number linux binary reference.
- `lock-timeout`: Timeout is the amount of time (in nanoseconds) to wait to obtain a file lock. Set to '0' waits indefinitely.

#### <a name="common">Common configuration directory</a>

```bash
-config-dir= 
```

Can be used to set the common location for all configuration files.

#### <a name="consul">Consul plugin</a>

```bash
-consul-config=
```

Connects Consul plugin to the Consul DB.

- `address`: IP Address of the consul server 
- `resync-after-reconnect`: this field runs resync procedure for all registered plugins in case the plugin loses connection to the database and then reconnects back 

#### <a name="crypto">Crypto-data plugin</a>

```bash
-cryptodata-config=
```

- `private-key-files`: Path to `.pem` files

#### <a name="etcd">ETCD plugin</a>

```bash
-etcd-config=
```

Connects ETCD plugin to the ETCD server.

- `endpoints`: One or more host IP addresses of the ETCD database servers. 
- `dial-timeout`: Timeout for the connection establishment, if not successful til then the connection fails. Value is in nanoseconds.
- `operation-timeout`: Operation timeout in nanoseconds.
- `insecure-transport:`: If set to `true`, the transport omits TLS usage.
- `insecure-skip-tls-verify`: If set to `false`, the client verifies the server's certificate chain and host name, otherwise TLS accepts any server certificate.
- `cert-file`: Path to the TLS certification file.
- `key-file`: Path to the TLS certification key.
- `ca-file` Path to CA file used to create a set of x509 certifications.
- `auto-compact`: ETCD auto compaction cycles. Set 0 to disable it.
- `resync-after-reconnect`: this field runs resync procedure for all registered plugins in case the plugin loses connection to the database and then reconnects back 
- `allow-delayed-start`: Can be useful to start the plugin without immediate ETCD connection. Note that the resync will be postponed as well since it is called after the successful connection.
- `reconnect-interval:`: Interval between connection attempts in nanoseconds. Has no effect if `allow-delayed-start` is disabled.

#### <a name="filesystem">Filesystem DB</a>

```bash
-filedb-config=
```

- `configuration-paths`: A set of files or directories with configuration files. If target is a directory, all .json or .yaml files are read.
- `status-path`: Path where the status data will be stored. If not defined, status is not propagated. File extension determines whether the data will be stored as .json or .yaml.

#### <a name="govppmux">GoVPPMux plugin</a>

```bash
-govpp-config=
```

The GoVPP wrapper plugin.

- `trace-enabled`: This option allows to turn on binary API duration measurement.
- `shm-prefix`: An important setting allows connecting the vpp-agent to the VPP with custom SHM prefix.
- `stats-socket-path`: by default set to `/run/vpp/stats.sock`, defines the path to the VPP stats socket.
- `resync-after-reconnect`: this field runs resync procedure for all registered plugins in case the plugin loses connection to the VPP and then reconnects back 
- `retry-request-count`: if VPP disconnects, this value defines how many times the reconnection can occur. Setting `retry-request-count` must be enabled in order to have effect.
- `retry-request-timeout`: Interval between VPP connection attempts. Settings `retry-request-count` and `retry-request-count` must be correctly set, otherwise this field has no effect.

#### <a name="grpc">GRPC plugin</a>

```bash
-govpp-config=
```

The GRPC connector plugin:

- `endpoint`: The definition of the GRP endpoint. It be defined as IP address with port for TCP, or as path to the unix domain socket file for UNIX.
- `permission`: Only relevant for unix domain socket as connection type, this field sets permission of the given file using standard three or four number linux binary reference.
- `force-socket-removal`: Only relevant for unix domain socket as connection type, the GRPC removes (re-creates) the socket file even if it already exists in designated path.
- `network`: Socket type, defaults to `tcp`. Other options are `tcp4`, `tcp6`, `unix` and `unixpacket`
- `max-msg-size`: Maximal message size for inbound messages. Defaults to 4096B if not set.
- `max-concurrent-streams`: Allows to set concurrent streams to each server transport.

Another flag is available for the GRPC plugin, allowing quick set of required port:

```bash
-grpc-port=
```

#### <a name="http">HTTP plugin</a>

```bash
-http-config=
```

- `endpoint`: An IP address of a HTTP server.
- `read-timeout`: The maximum time duration for reading the request including body (in nanoseconds).
- `read-header-timeout`: The amount of time allowed to tread request headers (in nanoseconds).
- `write-timeout`: The maximum duration before timing out writes of the response (in nanoseconds).
- `idle-timeout`: If keep-alive is enabled, this field defines the maximum time to wait for the next request.
- `max-header-bytes`: Allows to set the maximum number of bytes the server will read parsing the request header (keys, values) including the request line. This field does not limit the size of the request body.
- `enable-token-auth:` Enables HTTP token authentication.
- `users`: Requires enabled authentication, registers additional users with permissions. The default admin user does not need to be defined. Every user is defined by `name`, `password_hash` and `persmissions` (groups).
- `token-expiration` Is the time (in nanoseconds) when the token expires. It can be set to '0' to keep it valid forever.
- `password-hash-cost` Is a parameter for password hashing (range 4-31).
- `token-signature:` Is a key to sign tokens.

Another flag is available for the HTTP plugin, allowing quick set of required port:

```bash
-http-port=
```

#### <a name="kafka">Kafka plugin</a>

```bash
-kafka-config=
```

- `addrs`: A list of Kafka server addresses.
- `group_id:`: A consumer's group ID. 
- `TLS`: Crypto/TLS configuration.

#### <a name="scheduler">KVScheduler plugin</a>

```bash
-kvscheduler-config=
```

- `record-transaction-history`: If set to `true`, the transaction history is recorded 
- `transaction-history-age-limit`: Time in minutes defines how long is the transaction history stored.
- `permanently-recorded-init-period`: Set time in minutes.
- `enable-txn-simulation`: Set to `true` in order to enable transaction simulation.

#### <a name="linux">Linux plugin</a>

```bash
-linux-ifplugin-config=
```

- `disabled`: This option disables the linux plugin.
- `go-routines-count`: Allows to control how many go routines (at most) will split configured network namespaces to execute the Retrieve operation in parallel

#### <a name="iptables">Linux IPTables plugin</a>

```bash
-linux-iptablesplugin-config=
```

- `disabled`: This option disables the linux ip-tables plugin.
- `go-routines-count`: Allows to control how many go routines (at most) will split configured network namespaces to execute the Retrieve operation in parallel

#### <a name="linuxl3">Linux L3 plugin</a>

```bash
-linux-l3plugin-config=
```  

- `disabled`: This option disables the linux L3 plugin.
- `go-routines-count`: Allows to control how many go routines (at most) will split configured network namespaces to execute the Retrieve operation in parallel

#### <a name="linuxns">Linux Namespace plugin</a>

```bash
-linux-nsplugin-config=
```  

- `disabled`: This option disables the namespace plugin.

#### <a name="logging">Logging plugin</a>

```bash
-logs-config=
```  

- `default-level`: Default log level for every plugin. Options are `debug`, `info`, `warn`, `error`, `fatal`, `panic`. Overwritten with the environemnt variable `INITIAL_LOGLVL`.
- `loggers`: Allows to set custom log levels for plugins. Every entry requires plugin name and desired log level.
- `hooks`: Specifies a list of hook for logging to external links with respective parameters (protocol, address, port and levels) for given hook

#### <a name="mslabel">Microservice label</a>

```bash
-microservice-label=
``` 

The flag allows to set microservice label for given agent instance.
  
#### <a name="pmplugin">Process Manager plugin</a>

```bash
-processs-manager-config=
``` 

- `template-path`: Template path is a path where the templates will be stored in the filesystem.
  
#### <a name="redis">Redis plugin</a>

```bash
-redis-config=
```  

- `endpoint`: Redis endpoint IP address and port.

#### <a name="telemetry">Telemetry plugin</a>

```bash
-telemetry-config=
``` 

- `polling-interval`: Interval (in nanoseconds) of data read procedure from the VPP. Defaults to 30 seconds.
- `disabled`: Disables the telemetry plugin.


#### <a name="ifplugin">VPP Interface plugin</a>

```bash
-vpp-ifplugin-config=
``` 

- `mtu`: Default maximum transmission unit. The value is used if an interface without MTU is created (i.e. MTU in interface configuration is preferred).
- `status-publishers`:  VPP agent allows to send status data back to ETCD. To allow it, add desired status publishers. Currently supported for `etcd` and `redis` (both options can be chosen together)