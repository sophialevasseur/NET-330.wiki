## [Module 6](https://github.com/sophialevasseur/NET-330/wiki/Module-6)

* In this lab, we will be using Champlain and the CNCS labs as an example for implementing NAT.
* We will be using the following as a starting file:
   * [NET-330 NAT Lab Starter File-FA19.pkt](https://champlain.instructure.com/courses/2682564/files/407188697/download?wrap=1)[Download NET-330 NAT Lab Starter File-FA19.pkt](https://champlain.instructure.com/courses/2682564/files/407188697/download?download_frd=1)

# Goals:
## 1. Configure IP addressing/gateways on all PC's and Servers using the IP Subnet Table provided
| PC Name | IP Address | Subnet Mask | Gateway Address |
| - | - | - | - |
| Foster PC1 | 192.168.3.10 | 255.255.255.0 | 192.168.3.1 |
| Foster PC2 | 192.168.3.20 | 255.255.255.0 | 192.168.3.1 |
| Skiff PC1 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| Skiff PC2 | 192.168.1.20 | 255.255.255.0 | 192.168.1.1 |
| Internal SRV | 192.168.7.10 | 255.255.255.0 | 192.168.7.1 |
| Pub Web SRV | 192.168.7.20 | 255.255.255.0 | 192.168.7.1 |


## 2. Configure PAT on CC Border Router so that Foster and Skiff PC's can ping the BT server.(45 POINTS)
   1. Remember: Foster and Skiff are using private IP addresses (192.168....) - so they can use a shared public IP to access Internet services (such as the Burlington Telecom Server)
   2. Must demonstrate that NAT is working by showing ip nat translation table.  You will need to ping the server from CC pc's to generate entries in the table
   3. Hint: access lists can have more than one network in them - just enter a "access-list 1 permit..." line for each network that is allowed (Skiff and Foster)
   4. Remember: make sure to use an IP from the Champlain Public Network as the PAT pool address
   5. **Use Lab 6-2 as a reference for the configuration**

* Define Inside/Outside interfaces on CC Border Router
   * CC-Border>`enable`
   * CC-Border#`conf t`
   * CC-Border(config)#`interface fa0/0`
   * CC-Border(config-if)#`ip nat inside`
   * CC-Border(config-if)#`no shutdown`
   * CC-Border(config)#`interface fa0/1`
   * CC-Border(config-if)#`ip nat outside`
   * CC-Border(config-if)#`no shutdown`
<img width="471" height="182" alt="image" src="https://github.com/user-attachments/assets/7946d4e8-c4dd-4ff2-abb5-1a9cb939f1ed" />

* Create NAT Pool using CC Public Network address
   * CC-Border(config)#`ip nat pool test 219.93.144.1 219.93.144.1 netmask 255.255.255.0`
<img width="633" height="75" alt="image" src="https://github.com/user-attachments/assets/9e9fa151-b5d6-4455-bb0d-19ee97ce5c41" />

* Create Access Lists for BOTH Foster AND Skiff networks
   * CC-Border(config)#`access-list 1 permit 192.168.3.0 0.0.0.255`
   * CC-Border(config)#`access-list 1 permit 192.168.1.0 0.0.0.255`
<img width="468" height="104" alt="image" src="https://github.com/user-attachments/assets/a278e02c-cae9-41c9-8b95-d88a88a00d6b" />

* Apply PAT with overload
   * CC-Border(config)#`ip nat inside source list 1 pool test overload`
<img width="489" height="77" alt="image" src="https://github.com/user-attachments/assets/09daf24b-3ffe-4350-aac7-647ce52198da" />


* Verify PAT is working
   * CC-Border#`show ip nat translations`


## 3. Configure Static NAT on Border Router so that BT Server can access the Ireland Pub Web Server(15 POINTS)
   1. You want Internet users to be able to access your internal Public web server - but it is using a private address
   2. Pub Web Server is assigned a 192.168.7.0/24 address - but needs to be reached on a 219.93.144.0 address by BT server
   3. **Use Lab 6-1 as a reference**

* Static NAT command: 
   * CC-Border(config)#`ip nat inside source static 192.168.7.20 219.93.144.0`
<img width="568" height="70" alt="image" src="https://github.com/user-attachments/assets/5821ea83-31e7-415b-98a5-53e800db5582" />

* Verifying Static NAT: 
   * CC-Border#`show ip nat translations`
<img width="564" height="168" alt="image" src="https://github.com/user-attachments/assets/6142d186-fb4a-44b0-9862-e39a773edc52" />


