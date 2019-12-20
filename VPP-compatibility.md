In vpp-agent, we maintain compatibility with multiple versions of VPP using a single branch.

we need to do following for each VPP version:
- generate [Go code for the VPP binary API][binapi] using GoVPP's `binapi-generator`
- implement [VPP core API][core] and other VPP handler APIs (`vppcalls` packages) using the generated binapi
- [register the handler implementation][register] together along binapi messages used
- include a [blank import for the implemented handler package][import] to include in the build

To achieve multi-version support in the same build we need to pick the right implementation during runtime. Upon connecting to VPP we do a compatibility check by checking a list of binapi message. We try each include version one by one until we find one for which all messages pass the compatibility check.

[VPP handlers](https://github.com/ligato/vpp-agent/blob/dev/plugins/vpp/handlers.go#L85)

[binapi]: https://github.com/ligato/vpp-agent/tree/dev/plugins/vpp/binapi
[core]: https://github.com/ligato/vpp-agent/blob/dev/plugins/govppmux/vppcalls/vpp_handler_api.go#L27
[register]: https://github.com/ligato/vpp-agent/blob/dev/plugins/govppmux/vppcalls/vpp1908/vppcalls_handler.go#L32
[import]: https://github.com/ligato/vpp-agent/blob/dev/plugins/govppmux/plugin_impl_govppmux.go#L37-L40