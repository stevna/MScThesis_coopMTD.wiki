The outcome of the MTD mechanism as well as the results of the evaluation heavily depends on the chosen variables. This page gives an overview of the parameters and where they can be adapted.


## Server Side
The server includes a Configuration file at _/home/NewMain/workspace/server/MTDDeployerServer/Config.json_. There different parameters for both MTD techniques can be adapted. In the IP address change, the root IP can be chosen (e.g. 192.168.1.) and the three other parameters (_startIPDevices_, _endIPDevices_, _ServerIP_) are only the last octet of the root IP. Thus, if the _startIPDevices_ is 1, the _endIPDevices_ is 90, the range of IP addresses is 192.168.1.1-192.168.1.90. This IP range is important for the nmap scan that has two functions. The first is to get an IP address that is currently free in the network and the other is to get all devices in the network that might need a Telnet service port change. 

Regarding the port change, the parameters are 

## Client Side
### Detection time of Bashlite
This is not a real detection mechanisms, it just triggers the MTD mechanisms a specified number of seconds after Bashlite was found. This number of seconds can be changed in _/home/MalwareOne/workspace/monitoring/startBashAndSendToDepClient.sh_ for VM1. Two sleeps commands can be found there, the first is the one that has to be changed for the detection time. This is 10 seconds in the code. The second sleep is the time after which the entire infection/mitigation process is run again. This is 110 seconds in the code. Thus, an entire infection/mitigation process takes 120 seconds in the provided code. 

In the uncooperative and reactive approach in which the second machine gets also infected, this value also needs to be changed for VM2 in the _/home/MalwareTwo/workspace/monitoring/checkForBashliteAndStartMTD.sh_. There an _if_ statement can be found that checks whether the Bashlite client scripts run for more than 10 seconds and if so, initiates the MTD mechanism. 

 