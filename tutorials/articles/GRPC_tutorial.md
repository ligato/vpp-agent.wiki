This page describes how to use Ligato plugins to implement the gRPC

# GRPC tutorial

The tutorial shows how to use CN-Infra/VPP-Agent plugins in order to implement GRPC client or notification client. The main advantage is that the implementation is easy, short (in terms of code) but feature-rich. In the first part we create a generic GRPC client plugin which can send configuration to the VPP-Agent and in the second part, a notification client plugin which can watch on VPP-Agent notifications. Then we show how to use plugins to build a runnable application.

The tutorial assumes the GO environment is already properly set.

- [The GRPC plugin](#plugin)
- [The Agent wiring](#wiring)
- [The plugin usage](#usage)
  - [Config publisher](#configpublisher)
  - [Notification watcher](#notifwatcher)

The tutorial uses following folder structure:

```
src/grpc
│
└───cmd
│   │
│   └───client
│          main.go     
│        
└───plugins
    │
    └───grpc
           grpc_client.go
           options.go
```             

## <a name="client">The GRPC plugin</a>

In this section is described the procedure of creating the GRPC plugin. 

**1. Define GRPC client plugin skeleton** in `/grpc/plugins/grpc/grpc_client.go` consisting of main plugin structure, external dependencies and three functions `Init()`, `Close()` and `String()` required in order to implement [plugin interface](https://github.com/ligato/cn-infra/blob/master/infra/infra.go).
```go
package grpc

// The GRPC client plugin structure
type GRPCClient struct {
	Deps // external dependencies	
}

// Structure for plugin external dependencies  
type Deps struct {

}

// Initialization function, called when the agent in started
func (p *GRPCClient) Init() (err error) {
	return nil
}

// Close function, called on shutdown 
func (p *GRPCClient) Close() (err error) {
	return nil
}

// Plugin string representation
func (p *GRPCClient) String() string {
	return "GRPC-client"
}
```

2. **Provide required plugin external dependencies and local fields** for plugin infrastructure and the GRPC. The plugin infrastructure defines `PluginName`, enables CN-Infra-defined logging and support for plugin config file (if needed). The plugin should define GRPC connection and client (connection is kept in order to close it properly later).
```go
import (
	"github.com/ligato/cn-infra/infra"
	"github.com/ligato/vpp-agent/api/configurator"
	"google.golang.org/grpc"
)

...
type GRPCClient struct {
	Deps
	
	connection *grpc.ClientConn
    client     *configurator.ConfiguratorClient
}


type Deps struct {
    infra.PluginDeps
}

...
``` 

3. **Setup server connection to the GRPC.** The connection requires several parameters which can be provided from the outside (via flags or the config file). For simplicity, let's just hard-code the values. In order to add config file to the plugin, follow the respective tutorial. //TODO add link
```go
import (
	"net"
	"time"
	...
)


...

func (p *GRPCClient) Init() (err error) {
	p.connection, err = grpc.Dial("unix",
		// Or any other transport security
		grpc.WithInsecure(),
	    // Hardcoded TCP socket type, IP address and dial timeout (2s)
        grpc.WithDialer(net.DialTimeout("tcp", "0.0.0.0:9111", time.Second*2)),
    )
    if err != nil {
        return err
    }
	
	p.Log.Info("GRPC client is connected")
	
	return nil
}

...

// Dialer function used as a parameter for 'grpc.WithDialer'
func dialer(socket, address string, timeoutVal time.Duration) func(string, time.Duration) (net.Conn, error) {
	return func(addr string, timeout time.Duration) (net.Conn, error) {
		addr, timeout = address, timeoutVal
		return net.DialTimeout(socket, addr, timeoutVal)
	}
}
``` 

4. **Prepare GRPC client** able to send northbound configuration to the GRPC server (VPP-Agent) or watch notifications. The client object implements configurator client interface generated from [configurator proto file](https://github.com/ligato/vpp-agent/blob/master/api/configurator/configurator.proto).
```go
func (p *GRPCClient) Init() (err error) {
	p.connection, err = grpc.Dial("unix",
		grpc.WithDialer(dialer("tcp", "0.0.0.0:9111", time.Second*2)),
	)
	if err != nil {
		return err
	}

    p.Log.Info("GRPC client is connected")

    // GRPC client object 
	p.client = configurator.NewConfiguratorClient(p.connection)

	return nil
}
```

5. **Close the connection** on the plugin close. The complete GRPC client plugin code looks like this:
```go
package grpc

import (
	"github.com/ligato/cn-infra/infra"
	"github.com/ligato/vpp-agent/api/configurator"
	"google.golang.org/grpc"
	"net"
	"time"
)

// The GRPC client plugin structure
type GRPCClient struct {
	connection *grpc.ClientConn
	client     configurator.ConfiguratorClient

	Deps // external dependencies
}

// Structure for plugin external dependencies
type Deps struct {
	infra.PluginDeps
}

// Initialization function, called when the agent in started
func (p *GRPCClient) Init() (err error) {
	p.connection, err = grpc.Dial("unix",
		grpc.WithDialer(dialer("tcp", "0.0.0.0:9111", time.Second*2)),
	)
	if err != nil {
		return err
	}

    p.Log.Info("GRPC client is connected")

	p.client = configurator.NewConfiguratorClient(p.connection)
    
	return nil
}

// Close function, called on shutdown
func (p *GRPCClient) Close() (err error) {
	return p.connection.Close()
}

// Plugin string representation
func (p *GRPCClient) String() string {
	return "GRPC-client"
}

func dialer(socket, address string, timeoutVal time.Duration) func(string, time.Duration) (net.Conn, error) {
	return func(addr string, timeout time.Duration) (net.Conn, error) {
		addr, timeout = address, timeoutVal
		return net.DialTimeout(socket, addr, timeoutVal)
	}
}
``` 

The plugin is ready to use, with GRPC client ready. However is still needs to be [wired as the Agent application](#wiring). See also the [testing](#testing) section in order to learn how to use client to manage configuration or notifications.

## <a name="wiring">The Agent wiring</a>

**1. Prepare the plugin adapter for the Agent** in the `/grpc/plugins/options.go` file. It allows to load plugin as default setup or customize dependencies. The code:
```go
package grpc

// Default instance of the plugin (e.g. without custom dependencies)
var DefaultPlugin = *NewPlugin()

// Method to retrieve plugin instance with options (if defined)
func NewPlugin(opts ...Option) *GRPCClient {
	p := &GRPCClient{}

    // Unique plugin identification
	p.PluginName = "GRPC-client"

    // All custom options are set at this point
	for _, o := range opts {
		o(p)
	}
	
    // Initialize plugin infrastructure dependencies (logger)
	p.PluginDeps.Setup()

	return p
}

type Option func(*GRPCClient)
```

**2. Define the Agent as a top-level plugin** - prepare the structure in the `/grpc/cmd/client/main.go` with all methods required to implement the plugin interface. For simplicity, the structure defines only our GRPC plugin. 
```go
package main

import (
	"grpc/plugins/grpc"
)

type Agent struct {
	GRPC *grpc.GRPCClient
	
	// Other plugins
}

func New() *Agent {
	
	// Plugin dependency resolution
	
	return &Agent{
		GRPC:     &grpc.DefaultPlugin,
	}
}

func (Agent) Init() error {
	return nil
}

func (Agent) Close() error {
	return nil
}

func (Agent) String() string {
	return "Agent"
}
```

**3. Finish the Agent** adding code below to the `main.go`:
```go
package main

import (
	"github.com/ligato/cn-infra/agent"
	"tutorials/grpc/plugins/grpc"
)

func main() {
	// Prepare the Agent instance
	a := agent.NewAgent(
		agent.AllPlugins(New()),
	)

    // Start the Agent
	if err := a.Run(); err != nil {
		panic(err)
	}
}

type Agent struct {
	GRPC *grpc.GRPCClient
}

func New() *Agent {
	return &Agent{
		GRPC:     &grpc.DefaultPlugin,
	}
}

func (Agent) Init() error {
	return nil
}

func (Agent) Close() error {
	return nil
}

func (Agent) String() string {
	return "Agent-client"
}
```

**4. Start the Agent.** Now our client agent can be built to binary file and started with `./client`. 

The client is designated to communicate with another VPP-Agent server. The server can be started either via the default VPP-Agent application. Start the Agent with the `-grpc-config` flag and set the endpoint and network in the GRPC config file to the same value as in our GRPC client application, so they can communicate with each other.

## <a name="usage">The plugin usage</a>

The GRPC client application can connect to the Ligato-based GRPC server and offers a client object to communicate. In this part we show how to use the client to put GRPC configuration and how to watch on notifications.

#### <a name="configpublisher">Config publisher</a>

For the tutorial purpose, we simulate configuration provision from the client plugin `Init()`. During the init phase, a new go routine starts and puts example configuration to the GRPC server. Add the following code to the `/grpc/plugins/grpc/grpc_client.go`:

1. example setup in `configure()` method

```go
func (p *GRPCClient) configure() {
	time.Sleep(2*time.Second)
	_, err := p.client.Update(context.Background(), &configurator.UpdateRequest{
		Update: &configurator.Config{
			VppConfig: &vpp.ConfigData{
				Interfaces: []*vpp.Interface{
					{
						Name: "interface1",
						Type: vpp_interfaces.Interface_SOFTWARE_LOOPBACK,
						Enabled: true,
						IpAddresses: []string{"10.0.0.1/24"},
					},
				},
			},
		},
		FullResync: true,
	})
	if err != nil {
		p.Log.Errorf("Error putting GRPC data: %v", err)
		return
	}
	p.Log.Infof("GRPC data sent")
}
```

2. Update the `Init()`, run `configure` in go routine when the plugin is initialized:
```go
func (p *GRPCClient) Init() (err error) {
	p.connection, err = grpc.Dial("unix",
		grpc.WithInsecure(),
		grpc.WithDialer(dialer("tcp", "0.0.0.0:9111", time.Second*2)),
	)
	if err != nil {
		return err
	}

	p.client = configurator.NewConfiguratorClient(p.connection)

	p.Log.Info("GRPC client is connected")

    // Start GRPC configuration
	go p.configure()

	return nil
}
```

After running the `./client`, the example interface config is passed via GRPC to the VPP-Agent and configured on the VPP the VPP-Agent server is connected to.

#### <a name="notifwatcher">Notification watcher</a>

The GRPC client can be also used to receive automatic notifications from the VPP-Agent. Notifications currently work only for interfaces. Following steps explain how to prepare notification watcher. 

1. Add a `watchNotif()` method to the `grpc_client.go` code. Note that the notifications are polled periodically. Notifications are indexed on the server side (up to 100 notifications in the history), so the request is provided with next index which is incremented after every iteration. 
```go
func (p *GRPCClient) watchNotif() {
	p.Log.Info("Notification watcher started")
	var nextIdx uint32
	for {
		request := &configurator.NotificationRequest{
			Idx: nextIdx,
		}
		stream, err := p.client.Notify(context.Background(), request)
		if err != nil {
			p.Log.Error(err)
			return
		}
		var recvNotifs int
		for {
			notif, err := stream.Recv()
			if err == io.EOF {
				if recvNotifs == 0 {
					// Nothing to do
				} else {
					p.Log.Infof("%d new notifications received", recvNotifs)
				}
				break
			}
			if err != nil {
				p.Log.Error(err)
				return
			}

			p.Log.Infof("Notification[%d]: %v", notif.NextIdx-1, notif.Notification)
			nextIdx = notif.NextIdx
			recvNotifs++
		}
		
		time.Sleep(time.Second*1)
	}
}
```

2. Start the watcher in new go routine inside `Init()`:
```go
// Initialization function, called when the agent in started
func (p *GRPCClient) Init() (err error) {
	p.connection, err = grpc.Dial("unix",
		grpc.WithInsecure(),
		grpc.WithDialer(dialer("tcp", "0.0.0.0:9111", time.Second*2)),
	)
	if err != nil {
		return err
	}

	p.client = configurator.NewConfiguratorClient(p.connection)

	p.Log.Info("GRPC client is connected")
	// Start notification watcher
	go p.watchNotif()
	go p.configure()

	return nil
}
```

After starting the client, the GRPC client sends the interface configuration (as before) which is received in the VPP-Agent server and configured to the VPP. After that, the server sends notification back to the client. Here is the output log for the GRPC client for illustration:
```bash
INFO[0000] Starting agent version: v0.0.0-dev            BuildDate= CommitHash= loc="agent/agent.go(129)" logger=agent
INFO[0000] Starting agent with 2 plugins                 loc="agent/agent.go(199)" logger=agent
INFO[0000] GRPC client is connected                      loc="grpc/grpc_client.go(40)" logger=GRPC-client
INFO[0000] Agent started with 2 plugins (took 0s)        loc="agent/agent.go(168)" logger=agent
INFO[0000] Notification watcher started                  loc="grpc/grpc_client.go(89)" logger=GRPC-client
INFO[0004] GRPC data sent                                loc="grpc/grpc_client.go(85)" logger=GRPC-client
INFO[0006] Notification[0]: vpp_notification:<interface:<type:UPDOWN state:<name:"interface1" internal_name:"loop0" if_index:1 admin_status:UP oper_status:UP last_change:1550673364 phys_address:"de:ad:00:00:00:00" mtu:9216 statistics:<> > > >   loc="grpc/grpc_client.go(116)" logger=GRPC-client
INFO[0006] 1 new notifications received                  loc="grpc/grpc_client.go(107)" logger=GRPC-client
```



























## <a name="troubleshooting">Troubleshooting</a>
