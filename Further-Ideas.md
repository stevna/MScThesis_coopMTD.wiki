The whole setup so far gives are very good basis for further work. I present some ideas in this page and what would need to be changed (as far as I know) for them to work.

* The first possibility is to add more susceptible VMs to the network and test how the cooperative MTD mechanism improves the the overall infection time against an non-cooperative approach. This could be easily achieved, by just copying one of the existing virtual machines. This contains all the things needed, the only two things that would need to be changed are the username (to keep things clean) and the IP address of the just copied machine. The latter can be done in the _/etc/dhcpcd.conf_ file




