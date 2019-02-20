# Frequently Asked Questions

The list of frequently asked questions (feel free to add your own).

### VPP-Agent or the VPP crashed, or the behavior is different than expected
Please collect as much info as possible, especially:
* VPP-Agent version/commit ID
* VPP version/commit ID
* VPP-Agent logs (best with debug enabled)
* KVDB store dump if possible
* Description of what was tried to achieve

Then contact Ligato developers. We will solve the issue as fast as possible. Thank you for your contribution!

### VPP-Agent failed to start with error "VPP is incompatible: unknown message ..."
The version of the VPP API the Agent is trying to connect is different than supported. Please use the compatible VPP version (refer to the [vpp.env](https://github.com/ligato/vpp-agent/blob/master/vpp.env) in the VPP-Agent repository root) or use prepared images from the [docker-hub](https://hub.docker.com/r/ligato/vpp-agent).
If you have the local build of the VPP, you can try to re-generate binary API using the following command:
```
make generate-binapi
```
And try to run the Agent again. However, keep in mind that this procedure may cause the Agent to fail to build if there is any significant change in the VPP API against the supported version.

### VPP-Agent failed to start with the message "Agent failed to start before timeout"
The main cause it that some plugin hanged during the initialization phase. Check which plugin was initialized last (the log should help here). In case it is some connector plugin (ETCD, GoVPP mux,..), the most often cause is that some external server is not responding. If any KVDB or Kafka server or the VPP itself is properly configured (e.g. via .conf file), make sure it is accessible and responding. Otherwise, the plugin initialization procedure waits on successful connection and exceeds the defined timeout. 

### VPP-Agent failed to start with the message "You are trying to register same resync twice"
The agent tried to load two plugins with the same `PluginName`, mostly because two instances of any `DefaultPlugin` were used at once. If you need to specify multiple instances of the same plugin (e.g. two KVDB connections or HTTP servers), define it with `UseDeps()` option and define a custom name for each of them. //TODO link to some example

### VPP-Agent was closed with the message "mount --make-shared failed: permission denied"
A similar error is thrown during an attempt to manipulate a Linux namespace (create, read, ...) in non-privileged docker container, since this operation requires superuser privileges in the target host. The solution is to run the docker image with `--privileged` parameter. If it is not applicable in a given solution, the Linux plugin can be turned off (see how to do it //TODO add link to guide).   

### Certain VPP-Agent procedure end up with error "VPPApiError: (message with numeric return value)"
Such an error indicates binary API call failure. It means data were processed successfully by the Agent, but the VPP refused it for some reason. Please make sure configured data are complete, and in the required format. Also, this kind of errors can suddenly appear while switching to different VPP version - in that case, it is the most likely bug in the Agent caused by external dependency.

### Data were put to the KVDB but nothing happened
Make sure that:
* The VPP-Agent is connected to given KVDB
* The plugin configuring given data type is loaded (watcher to the key type was started)
* The microservice label is defined correctly in the key inside KVDB, and in the Agent
* The key is in the correct format (please refer to the [user guide](../User-Guide.md) and find appropriate plugin documentation)
* If the Redis database is used, make sure the event notifications are allowed (they are usually disabled by default). If not, enable it with command `config SET notify-keyspace-events KA` (use for example `redis-cli`), and try again



