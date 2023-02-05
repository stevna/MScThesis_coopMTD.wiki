The outcome of the MTD mechanism as well as the results of the evaluation heavily depends on the chosen variables. This page gives an overview of the parameters and where they can be adapted.


## Server Side
The server includes a Configuration file at _/home/NewMain/workspace/server/MTDDeployerServer/Config.json_. There different parameters for both MTD techniques can be adapted. In the IP address change, the root IP can be chosen (e.g. 192.168.1.) and the three other parameters (_startIPDevices_, _endIPDevices_, _ServerIP_) are only the last octet of the root IP. Thus, if the _startIPDevices_ is 1, the _endIPDevices_ is 90, the range of IP addresses is 192.168.1.1-192.168.1.90. This IP range is important for the nmap scan that has two functions. The first is to get an IP address that is currently free in the network and the other is to get all devices in the network that might need a Telnet service port change. 

Regarding the port change, the parameters are the beginning port where the susceptible machine should start looking for free ports (_startOfPossible_), the last port (_endOfPossible_) where the susceptible should look, the time after which the client should change back to port 23 (_timeToChangeBack_), and the maximum attempts that potential ports should be looked up (_maxTryOfNewPorts_). 


## Client Side
### Detection time of Bashlite in Both Reactive Approaches
This is not a real detection mechanisms, it just triggers the MTD mechanisms a specified number of seconds after Bashlite was found. This number of seconds can be changed in _/home/MalwareOne/workspace/monitoring/startBashAndSendToDepClient.sh_ for VM1. Two sleeps commands can be found there, the first is the one that has to be changed for the detection time. This is 10 seconds in the code. The second sleep is the time after which the entire infection/mitigation process is run again. This is 110 seconds in the code. Thus, an entire infection/mitigation process takes 120 seconds in the provided code. 

In the uncooperative and reactive approach in which the second machine gets also infected, this value also needs to be changed for VM2 in the _/home/MalwareTwo/workspace/monitoring/checkForBashliteAndStartMTD.sh_. There an _if_ statement can be found that checks whether the Bashlite client scripts run for more than 10 seconds and if so, initiates the MTD mechanism. 

### Proactive Approach
This is a bit more complex, as there is a random component in the start of Bashlite and the start of the MTD mechanism. These are also the two parameters that can be changed. The start of Bashlite can be changed in _/home/MalwareOne/workspace/runAllProActive/startBashProActive.sh_. There, a random number between 60 and 120 is created, which is the interval with which Bashlite runs. The start of the MTD techniques can be fixed in the _/home/MalwareOne/workspace/runAllProActive/startMTDProactive2.sh_. There, an if statement can be found, where the very first time, Bashlite is executed 20 seconds after the _runall.sh_ is run and after that it is run every 60 seconds. 
NOTE: These values can be changed, but the creation of a cooperative but proactive approach was not the main goal of this thesis, meaning that the whole setup is not done for that. Changing these parameters might make that this approach is not working correctly anymore. Please refer to the page ... for that. 

 