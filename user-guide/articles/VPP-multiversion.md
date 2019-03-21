# VPP multi-version support

The vpp-agent is highly dependent on the VPP binary API used to send and receive various types of VPP messages. The VPP API is changing over time, adding new binary calls or changing or removing existing ones. The latter is the most crucial from the vpp-agent perspective since it introduces incompatibilities between vpp-agent and the VPP.
It is important to mention that the vpp-agent does a compatibility check in the govpp multiplex plugin (an adapter of the govpp - the govpp component provides API for communication with the VPP). The compatibility check attempts to read and ID of the provided message. If just one message is not found (validation if the cyclic redundancy code), the VPP is considered incompatible and the vpp-agent will not connect. Successful message validation is essential for a successful connection. It means that the vpp-agent is tightly bound to the version of the VPP (the reason why the vpp-agent image is shipped together with compatible VPP version).

This concept may cause some inconveniences, especially when the vpp-agent needs to be quickly switched to different VPP which is not compatible.

### VPP compatibility

The vpp-agent bindings are generated from the VPP JSON API definitions. Those can be found in the path `/usr/share/vpp/api`. Full VPP installation is required if definitions should be generated. The JSON API definition is then transformed to the `*.ba.go` file using `binapi-generater` which is a part of the govpp project. All generated structures implement the govpp `Message` interface which allows getting message name, CRC or message type, and represents generic type for all messages sent via the VPP channel.

Example:
```go
type CreateLoopback struct {
	MacAddress []byte `struc:"[6]byte"`
}

func (*CreateLoopback) GetMessageName() string {
	return "create_loopback"
}
func (*CreateLoopback) GetCrcString() string {
	return "3b54129c"
}
func (*CreateLoopback) GetMessageType() api.MessageType {
	return api.RequestMessage
}
```

The code above is generated from `create_loopback` within the `interface.api.json`. The structure represents binary API request call and usually contains a set of fields which can be defined to required values (like MAC address of the loopback interface in this case). Every request call requires a response:

```go
type CreateLoopbackReply struct {
	Retval    int32
	SwIfIndex uint32
}

func (*CreateLoopbackReply) GetMessageName() string {
	return "create_loopback_reply"
}
func (*CreateLoopbackReply) GetCrcString() string {
	return "fda5941f"
}
func (*CreateLoopbackReply) GetMessageType() api.MessageType {
	return api.ReplyMessage
}
``` 

Every response has a `Retval` field, which is 0 if the API call was successful. In case of any error, the field contains a numerical index of VPP-defined error message. Other fields can be present (usually some information generated within the VPP, as the `SwIfIndex` of the created interface in this case). Notice that the response message has the same name but with `Reply` suffix. Other types of messages may serve to obtain various information from the VPP - those API calls have suffix `Dump` (the reply message is with `Details`).

If the JSON API changed, it must be regenerated in the vpp-agent in order to be compatible again (and all changes caused by the modified binary API structures must be resolved, like added, removed or renamed fields). This process can be time-consuming sometimes (depends on the size of the difference). In order to minimize updates for various VPP versions, the vpp-agent introduced multi-version support. 

### Multi-version

The vpp-agent multi-version support allows switching to the different VPP version (with different API) without any changes to the vpp-agent itself and without any need to rebuild the vpp-agent binary. Plugins can now obtain the version of the VPP there the agent is trying to connect and initialize the correct set of `vppcalls` - base methods preparing API requests for the VPP. 



 






 

   

