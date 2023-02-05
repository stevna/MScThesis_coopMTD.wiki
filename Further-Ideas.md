The whole setup so far gives are very good basis for further work. I present some ideas in this page and what would need to be changed (as far as I know) for them to work.

* The first possibility is to add more susceptible VMs to the network and test how the cooperative MTD mechanism improves the the overall infection time against an non-cooperative approach. This could be easily achieved, by just copying one of the existing virtual machines. This contains all the things needed, the only two things that would need to be changed are the username (to keep things clean) and the IP address of the just copied machine. The latter can be done in the _/etc/dhcpcd.conf_ file

* Bashlite could be made more sophisticated. This is probably the first thing that should be done when this work is continued. This would lead to several advantages. For now, the IP address of the susceptible is hardcoded in Bashlite, which leads to required adaptions of the MTD technique on VM2 (switches only between 2 IP address options). If this IP address would not be hardcoded, the normal MTD techniques could be used. To achieve this, the _getRandomPublicIP()_ would need to be changed accordingly. Other options are to improve the expect script that sends and executes the client file from the server to a susceptible machine found by the scanner of an infected machine. This expect script currently is slow, as the Telnet connection takes some time and several sleeps were required for it to work. A faster expect script might be more realistic. 

* Another option is to further explore the proactive vs the reactive approach by changing the parameters for the proactive approach. This probably would need further adaptions as the creation of such an approach was not the main goal of this thesis. 

* Another option is to make the MTD mechanism more sophisticated. Some options for that are to make the _nmap_ scan faster or to change the overall architecture to e.g. a P2P architecture. 






