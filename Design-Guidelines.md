## Defining Protobuf Models

All defined Protobuf models should follow official [Style Guide](https://developers.google.com/protocol-buffers/docs/style).

### Name field (Label)

Configuration items should be logically named with _name_ fields only when:

- there can be multiple items with the same values (e.g. ACLs, static routes, ..)
- there is no primary key (e.g. sw_if_index for interfaces)
- there are too many fields needed to include in the key for unique identification (and tagging is supported)
- there is more to the item than just it's value (e.g. interface "goes" somewhere)
- the item is already "logical" (e.g. bridge domain)

*TODO: add more guidelines..*