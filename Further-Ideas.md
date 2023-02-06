The whole setup so far gives a very good basis for further work. On this page, I present some ideas and what would need to be changed (as far as I know) to make them work.

* The first possibility is to add more susceptible VMs to the network and test how the cooperative MTD mechanism improves the overall infection time compared to a non-cooperative approach. This could be easily accomplished by simply copying one of the existing virtual machines. The only two things that would need to be changed are the username (to keep things clean) and the IP address of the just copied machine. The latter can be done in the _/etc/dhcpcd.conf_ file.

* Bashlite could be made more sophisticated. This is probably the first thing to do if this work continues. This would have several advantages. At the moment, the IP address of the vulnerable is hardcoded into Bashlite, which leads to necessary adaptations of the MTD technique on MalwareTwo (it only switches between 2 IP address options). If this IP address would not be hardcoded, the normal MTD techniques could be used. To achieve this, the _getRandomPublicIP()_ would need to be modified accordingly. Other options are to improve the expect script that sends and executes the client file from the server to a vulnerable machine found by the scanner of an infected machine. This expect script is currently slow because the telnet connection takes some time and several sleeps were required for it to work. A faster expect script may be more realistic. 

* Another option is to further explore the proactive vs. reactive approach by changing the parameters for the proactive approach. This would probably require further customization as creating such an approach was not the main goal of this thesis. 

* Another option is to make the MTD mechanism more sophisticated. Some options for this are to make the _nmap_ scan faster or to change the whole architecture to e.g. a P2P architecture. 





