# Testing scenarios

- [[Unit tests|Testing-scenarios#unit-tests]]
  > _These tests should test functionality at the package level._

- [[Scenario tests|Testing-scenarios#scenario-tests]]
  > _Theses tests basically test whole agent while mocking all external services (ETCD, VPP, etc.). This means they should be called from northbound API and then check that various related plugins act as expected._

## Unit tests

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

- **memif suite**
  * [ ] add/delete interface
- **ifplugin/l2plugin integration**
  * [ ] add/remove bridge domain with interfaces
  * [ ] add/remove interfaces to/from existing bridge domain
  * [ ] add interface, bridge domain and FIB entry (also in reversed order)
  * [ ] configure FIB entry, then remove interface
- **ifplugin/l3plugin integration**
  * [ ] add interface and arp entry (also in reversed order)
  * [ ] add interface and route (also in reversed order)

