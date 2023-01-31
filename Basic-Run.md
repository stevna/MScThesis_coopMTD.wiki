As already mentioned, there are three different environments. For each environment there is a runall.sh script. It is important to follow the order, as VM1 will automatically start Bashlite with the runall script and everything else should be ready for it. The script will run **continuously**, so it must be stopped manually. 


## Run uncooperative and reactive approach:
1. Run the following file on the server: /home/NewMain/workspace/server/runAllUnCoop/runAll.sh
2. Run the following file on the VM2: /home/MalwareTwo/workspace/runAllUnCoop/runAll.sh
3. Run the following file on the VM1: \t /home/MalwareOne/workspace/runAllUnCoop/runAll.sh

## Run cooperative and reactive approach:
1. Run the following file on the server: /home/NewMain/workspace/server/runAllNormal/runAll.sh
2. Run the following file on the VM2: /home/MalwareTwo/workspace/runAllNormaly/runAll.sh
3. Run the following file on the VM1: \t /home/MalwareOne/workspace/runAllNormaly/runAll.sh

## Run cooperative and proactive approach:
1. Run the following file on the server: /home/NewMain/workspace/server/runAllProActive/runAll.sh
2. Run the following file on the VM2: /home/MalwareTwo/workspace/runAllProActive/runAll.sh
3. Run the following file on the VM1: \t /home/MalwareOne/workspace/runAllProActive/runAll.sh


## Clean everything with the killall.sh:
After the runall.sh has been stopped, you should run the **killall.sh** in the same folder on every machine as the corresponding runall.sh. This will ensure that each script is properly terminated. 


