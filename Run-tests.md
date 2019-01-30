# Run tests
### VM(s) -ubuntu:
  - required: python, robotframework, docker

  - install Docker CE: https://docs.docker.com/install/linux/docker-ce/ubuntu/#prerequisites
  - install other:

       - sudo apt-get update
       - sudo apt-get upgrade
       - sudo apt-get install git
       - sudo apt-get install python
       - sudo apt-get install python3
       - sudo apt-get install python-pip
       - sudo apt-get install python-paramiko
       - sudo pip install requests
       - sudo pip install robotframework
       - sudo pip install robotframework-sshlibrary
       - sudo pip install -U robotframework-requests
       - sudo pip install --upgrade robotframework-httplibrary

  - SSH connection between VMs:
      - sudo apt-get install openssh-server
      - ssh-keygen
      - ssh xxx@192.168.100.XX

### Clone git vpp-agent:
  - git clone https://github.com/ligato/vpp-agent.git


### Download docker images(VM where you will run tests):
      - docker pull ligato/dev-cn-infra:latest              
      - docker pull ligato/prod_sfc_controller:latest              
      - docker pull quay.io/coreos/etcd:v3.0.16             
      - docker pull spotify/kafka:latest 
      - docker pull ligato/dev_sfc_controller:latest 
      - docker pull ligato/vpp-agent:dev 
      - docker pull ligato/dev-vpp-agent:dev

### Setup local variables:
      - .../vpp-agent/tests/robot/variables/jozo_local_variables.robot

        - IP- VM where you will run tests
        - USER/PASS on this VM
        - Image witch you will use

      - .../vpp-agent/tests/robot/variables/common_variables.robot
        -  If you have docker without sudo, then you need change "sudo docker" on line 7, to "docker"

### Make directory on VM(VM where you will run tests):
      - sudo mkdir /run/vpp


### Run test:
      - Change directory to folder with tests:
        - cd .../vpp-agent/tests/robot/suites/crud/
      - Run test
        - pybot --loglevel TRACE -v VARIABLES:jozo_local loopback_crud.robot

### Test results:
      - log file, ...:
        - .../vpp-agent/tests/robot/suites/crud/
      - logs: vpp-agent, etcd, ...:
        - .../vpp-agent/tests/robot/suites/crud/results



### On jenkins:
    **- Jenkis have some parameters:**
        - docker image name
        - config file
        - git repo
        - slave number(where have to be run)

      **- Execute shell in jenkins(example):**
        ****- Example 1(test suite):****

	df -h /; docker system df; docker images; docker ps -as

	# checking proxy in export
	export http_proxy https_proxy

	echo "--------------------"
	echo "VERSION: $(git describe --tags --dirty)"
	echo "--------------------"
	echo " Pulling images"
	echo "--------------------"
	docker pull $DEV_IMAGE_NAME
	#docker pull $PROD_IMAGE_NAME
	docker pull $SFC_IMAGE_NAME
	echo "--------------------"

	# Execute tests
	echo "$ROBOT_OPTIONS"

	pybot \
		-v AGENT_VPP_IMAGE_NAME:${DEV_IMAGE_NAME} \
		-v SFC_CONTROLLER_IMAGE_NAME:${SFC_IMAGE_NAME} \
		./tests/robot/suites/crud

	mkdir -p results/data/
	cp xunit.xml results/data/

	echo "--------------------"
	docker images; docker system df; df -h /

      ****- Example 2(one test):****
	
	export
	cd tests/robot/suites/trafficIPv6/ip_route
	git rev-parse HEAD

	pybot --nostatusrc --loglevel TRACE:INFO --consolecolors on -v VARIABLES:jmedved --exclude ExpectedFailure \
		-v AGENT_VPP_IMAGE_NAME:${DEV_IMAGE_NAME} \
		test1_ip_routeIPv6.robot

- [[Run tests](https://github.com/ligato/vpp-agent/wiki/Run-tests)]
