**Table of contents:**

* **VPP**
  - [Coverage](#coverage)
  - [Testing scenarios](#tscenarios)
  - [Unit tests](#unittests)
  - [How to run tests locally](#htrtl)

# <a name="coverage">Coverage</a>

|branch|coverage|
|---|---|
| master | [![Coverage Status](https://coveralls.io/repos/github/ligato/vpp-agent/badge.svg?branch=master)](https://coveralls.io/github/ligato/vpp-agent?branch=master) |
| pantheon-dev | [![Coverage Status](https://coveralls.io/repos/github/ligato/vpp-agent/badge.svg?branch=pantheon-dev)](https://coveralls.io/github/ligato/vpp-agent?branch=pantheon-dev) |
| dev | [![Coverage Status](https://coveralls.io/repos/github/ligato/vpp-agent/badge.svg?branch=dev)](https://coveralls.io/github/ligato/vpp-agent?branch=dev) |

# <a name="tscenarios">Testing scenarios</a>
  > _Theses tests basically test whole agent while mocking all external services (ETCD, VPP, etc.). This means they should be called from northbound API and then check that various related plugins act as expected._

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
- **ifplugin resync**
  * [ ] add interfaces of every type, restart agent & vpp 
  * [ ] add interfaces of every type, restart agent only
  * [ ] add/remove interfaces while agent is off with empty VPP
  * [ ] add/remove interfaces while agent is off with configured VPP
  * [ ] start agent with unknown interface on VPP (ETCD config does not exist)   

# <a name="unittests">Unit tests</a>
  > _These tests should test functionality at the package level._

- **ifplugin**
  * [ ] ...
- **l2plugin**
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

# <a name="htrtl">How to run tests locally</a>

The following text describes how to run robot test suites (locally or in any other environment).

### VM(s) -ubuntu:
  - required: python, robotframework, docker

  - install Docker CE: https://docs.docker.com/install/linux/docker-ce/ubuntu/#prerequisites
  - install other:
```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install git
sudo apt-get install python
sudo apt-get install python3
sudo apt-get install python-pip
sudo apt-get install python-paramiko
sudo pip install requests
sudo pip install robotframework
sudo pip install robotframework-sshlibrary
sudo pip install -U robotframework-requests
sudo pip install --upgrade robotframework-httplibrary
```

  - SSH connection between VMs:
```
sudo apt-get install openssh-server
ssh-keygen
ssh xxx@192.168.100.XX
```

### Clone git vpp-agent:
```
git clone https://github.com/ligato/vpp-agent.git
```

### Download docker images(VM where you will run tests):
```
docker pull ligato/dev-cn-infra:latest             
docker pull ligato/prod_sfc_controller:latest          
docker pull quay.io/coreos/etcd:v3.0.16             
docker pull spotify/kafka:latest 
docker pull ligato/dev_sfc_controller:latest 
docker pull ligato/vpp-agent:dev 
docker pull ligato/dev-vpp-agent:dev
```

### Setup local variables:
      - .../vpp-agent/tests/robot/variables/jozo_local_variables.robot

        - IP- VM where you will run tests
        - USER/PASS on this VM
        - Image witch you will use

      - .../vpp-agent/tests/robot/variables/common_variables.robot
        -  If you have docker without sudo, then you need change "sudo docker" on line 7, to "docker"

### Make directory on VM(VM where you will run tests):
```
sudo mkdir /run/vpp
```

### Run test:
  - Change directory to folder with tests:
```
cd .../vpp-agent/tests/robot/suites/crud/
```
  - Run test
 ```
pybot --loglevel TRACE -v VARIABLES:jozo_local loopback_crud.robot
```

### Test results:
      - robot log file, ...:
        - .../vpp-agent/tests/robot/suites/crud/
      - logs: vpp-agent, etcd, ...:
        - .../vpp-agent/tests/robot/suites/crud/results
