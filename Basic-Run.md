As already mentioned, there are three different environments. For each environment there is a _runall.sh_ script. This script starts the MTD mechanism as well as all data collection scripts for the evaluation. If you only want to run the mechanism, please refer to the specific instructions and/or modify the _runall.sh_ script accordingly. 

It is important to follow the order of the commands, as VM1 will automatically start Bashlite with the runall script and everything else should be ready for it. Ideally, a few seconds are waited before the runall.sh on the VM1 is started. The script will run **continuously**, so it must be stopped manually. Don't start the runall.sh scripts with _sudo_ as the Deployer Server will be quite slow. The runall.sh script will ask for the _sudo_ password and then automatically start the corresponding scripts with _sudo_.


## Running the uncooperative and reactive approach:
1. Run the following file on the server: /home/NewMain/workspace/server/runAllUnCoop/runAll.sh
2. Run the following file on the MalwareTwo: /home/MalwareTwo/workspace/runAllUnCooo/runAll.sh
3. Run the following file on the MalwareOne: /home/MalwareOne/workspace/runAllUnCoop/runAll.sh

## Running the cooperative and reactive approach:
1. Run the following file on the server: /home/NewMain/workspace/server/runAllNormal/runAll.sh
2. Run the following file on the MalwareTwo: /home/MalwareTwo/workspace/runAllNormaly/runAll.sh
3. Run the following file on the MalwareOne: /home/MalwareOne/workspace/runAllNormaly/runAll.sh

## Running the cooperative and proactive approach:
1. Run the following file on the server: /home/NewMain/workspace/server/runAllProActive/runAll.sh
2. Run the following file on the MalwareTwo: /home/MalwareTwo/workspace/runAllProActive/runAll.sh
3. Run the following file on the MalwareOne: /home/MalwareOne/workspace/runAllProActive/runAll.sh


## Clean everything with the killall.sh:
After the runall.sh has been stopped, you should run the **killall.sh** in the same folder on every machine as the corresponding runall.sh. This will ensure that each script is properly terminated. This must be run with _sudo_. Examples for the cooperative and reactive environment:
1. Run the following file on the Server: sudo /home/NewMain/workspace/server/runAllNormal/killAll.sh
2. Run the following file on the MalwareTwo: sudo /home/MalwareTwo/workspace/runAllNormaly/killAll.sh
3. Run the following file on the MalwareOne: sudo /home/MalwareOne/workspace/runAllNormaly/killAll.sh


