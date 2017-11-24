# Testing scenarios

## Unit tests

_These tests should test functionality at the package level._

- **ifplugin**
  * [ ] ...
- **l2plugin** - [@jgloncak](https://github.com/jgloncak)
  * [ ] ...
  - **bdidx**
    * [ ] index metadata
    * [ ] register/unregister name
    * [ ] lookup index
    * [ ] lookup name
    * [ ] lookup by iface name
- **l3plugin**
  * [ ] ...
- **l4plugin**
  * [ ] ...

## Scenario tests

_Theses tests basically test whole agent while mocking all external services (ETCD, VPP, ..). This means they should be called from northbound API and then check that various related plugins act as expected._

- **memif suite**
  * [ ] add/delete interface