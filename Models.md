## VPP

| Section | Object | Element | Subject | Depends on |
|---|---|---|---|---|
|Interfaces|Interface|-  |interface existence|-|
|Interfaces|Interface|Vrf|VRF assignment     |VRF existence|
|L2|BridgeDomain|-|bridge domain existence|-|
|L2|BridgeDomain|Interfaces|interface assignment|interface existence (name)|
|L2|FibEntry|-|fib entry existence|bridge domain existence (bridge_domain)|
|||||interface existence (bridged_virtual_interface)|

## Linux

| Section | Object | Element | Subject | Depends on |
|---|---|---|---|---|
|Interfaces|Interface|-  |interface existence|-|
