This page contains recommended guidelines for defining northbound proto models.

### Name field

Configuration items should be logically named only when:

- there can be multiple items of the same value (i.e. no primary keys in the value) - e.g. ACLs
- there are too many fields needed to include in the key for unique identification (and tagging is supported)
- there is more to the item than just it's value - e.g. interface "goes" somewhere
- the item is already "logical" - e.g. bridge domain

*TODO: add more..*