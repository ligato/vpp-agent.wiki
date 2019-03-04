This page contains information how to do integration tests for VPP Agent.

# How to write test

The following text describes how to write robot test suites (locally or in any other environment).

### Clone git vpp-agent:
```
git clone https://github.com/ligato/vpp-agent.git
```

### Crete file
you need create file in(choose: crud, crudIPv6, traffic, tafficIPv6, ...):
```
../vpp-agent/tests/robot/.../testname.robot
```
Example:
```
../vpp-agent/tests/robot/suites/crudIPv6/acl_crudIPv6.robot
```

### Setup test

If you have created file, you need define(libraries, resources, variables, tags):
```
Library      OperatingSystem
Library      Collections
resorces
Resource     ../../variables/${VARIABLES}_variables.robot
Resource     ../../libraries/all_libs.robot
*** Variables ***
...

Force Tags        crud     IPv6    #(ExpectedFailure, traffic, misc, sfc)

Suite Setup       Testsuite Setup
Suite Teardown    Suite Cleanup
Test Setup        TestSetup
Test Teardown     TestTeardown
```

If you need add another libraries, then you add lib in to -All libraries:
```
../vpp-agent/tests/robot/libraries/all_libs.robot
```

### Core part of test
Configuring test enviroment

```
Configure Environment
    [Tags]    setup
    Configure Environment 8
```

Somethimes you can use next keyword for other needed configuration. Its means interfaces, fill files, routes, ... .

### Mostly used in test
* This part make snapshots ETCD. This is needed for better debugging tests and finding bugs.

```
TestSetup
    Make Datastore Snapshots    ${TEST_NAME}_test_setup

TestTeardown
    Make Datastore Snapshots    ${TEST_NAME}_test_teardown
```

* "Wait until Keyword" is used if can be needed wait for configuration
```
Wait Until Keyword Succeeds   ${WAIT_TIMEOUT}   ${SYNC_SLEEP}    
```



sdfdssdfsdf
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
