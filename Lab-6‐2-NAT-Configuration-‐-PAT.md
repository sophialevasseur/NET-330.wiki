## [Module 6](https://github.com/sophialevasseur/NET-330/wiki/Module-6)

# NAT Configuration - PAT (Port Address Translation):

1. In Dynamic Nat, translations are made IP to IP. So you need as many global IP address as you have inside local address. That's an issue if you have few global IP address and hundreds of inside local address to translate. In such situations, you need to use PAT.

2. For this lab,  we are going to configure the topology below so that the private address PC's (on the 192.168.0.0/24 network) will all use 30.0.0.120 as their (shared) Public IP address

## Lab Topology
* Use [NAT-PAT-Lab-2.pkt](https://champlain.instructure.com/courses/2682564/files/407188785?wrap=1)[Download NAT-PAT-Lab-2.pkt](https://champlain.instructure.com/courses/2682564/files/407188785/download?download_frd=1) as starter file.

* In this example our internal network is using the 192.168.0.0 network and we have one public ip addresses to use- 30.0.0.120.

   * Router1  is going to be the NAT device

