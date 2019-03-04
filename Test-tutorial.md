This page contains information how to do integration tests for VPP Agent.

# How to write test

## <a name="htrtl">How to run tests locally</a>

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
Clone git vpp-agent:
git clone https://github.com/ligato/vpp-agent.git