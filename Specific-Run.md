The following scripts only start the MTD mechanism. I recommend using or customizing the _runall.sh_ script if you want to run the evaluation scripts as well, otherwise there are too many files.

## Run uncooperative and reactive approach:
### Server
1. Run the Deployer Client: python /home/NewMain/workspace/server/MTDDeployerClient/listenToDevices.py
2. Run the Deployer Server: python python /home/NewMain/workspace/server/MTDDeployerServer/NonCooperativeSolution/listenToDeployerClientNonCooperative.py
3. Run the Bashlite Server: sudo /home/NewMain/workspace/server/server 6667 1
4. Optional: Connect to Bashlite Server with: telnet 192.168.1.10 8888 (can be done from the same machine)

### MalwareTwo
1. Run the listenToDeployerServer:  python3 /home/MalwareTwo/workspace/monitoring/listenToDeployerServer.py
2. Run the check for Bashlite: /home/MalwareTwo/workspace/monitoring/checkForBashliteAndStartMTD.sh

### MalwareOne
1. Run the listenToDeplyoerServer: python3 /home/MalwareOne/workspace/monitoring/listenToDeployerServer.py
2. Start Bashlite and send to Deployer Client: /home/MalwareOne/workspace/monitoring/startBashAndSendToDepClient.sh




***

## Run cooperative and reactive approach:
### Server
1. Run the Deployer Client: python /home/NewMain/workspace/server/MTDDeployerClient/listenToDevices.py
2. Run the Deployer Server: python python /home/NewMain/workspace/server/MTDDeployerServer/listenToDeployerClient.py
3. Run the Bashlite Server: sudo /home/NewMain/workspace/server/server 6667 1
4. Optional: Connect to Bashlite Server with: telnet 192.168.1.10 8888 (can be done from the same machine)

### MalwareTwo
1. Run the listenToDeployerServer:  python3 /home/MalwareTwo/workspace/monitoring/listenToDeployerServer.py


### MalwareOne
1. Run the listenToDeployerServer: python3 /home/MalwareOne/workspace/monitoring/listenToDeployerServer.py
2. Start Bashlite and send to Deployer Client: /home/MalwareOne/workspace/monitoring/startBashAndSendToDepClient.sh



***

## Run cooperative and reactive approach:
### Server
1. Run the Deployer Client: python /home/NewMain/workspace/server/MTDDeployerClient/listenToDevices.py
2. Run the Deployer Server: python python /home/NewMain/workspace/server/MTDDeployerServer/listenToDeployerClient.py
3. Run the Bashlite Server: sudo /home/NewMain/workspace/server/server 6667 1
4. Optional: Connect to Bashlite Server with: telnet 192.168.1.10 8888 (can be done from the same machine)

### MalwareTwo
1. Run the listenToDeployerServer:  python3 /home/MalwareTwo/workspace/monitoring/listenToDeployerServer.py


### MalwareOne
1. Run the listenToDeployerServer: python3 /home/MalwareOne/workspace/monitoring/listenToDeployerServer.py
2. Start Bashlite and send to Deployer Client: /home/MalwareOne/workspace/monitoring/startBashAndSendToDepClient.sh

