## [Module 9](https://github.com/sophialevasseur/NET-330/wiki/Module-9)

# Lab 1 Goals:
* Using the Starter File: [Build-a-Net-with-BGP-Starter.pkt](https://champlain.instructure.com/courses/2682564/files/407188665/download?wrap=1)[Download Build-a-Net-with-BGP-Starter.pkt](https://champlain.instructure.com/courses/2682564/files/407188665/download?download_frd=1). 

1. Only configure Foster 202 Co. Network - ISP's and Remote Sites are the next lab (Challenge 2)
2. Configure Interfaces 
3. Configure BTV Multi-Layer Switch VLANs 
4. Set up OSPF Routing
5. Ping successfully among BTV-User, BTV-DC, and MTL networks
* Recommended Steps and Hints

| Network Name | Network IP | Subnet Mask | CIDR Notation |
| - | - | - | - |
| BTV-MTL Link | 172.16.0.0 | 255.255.255.252 | /30 |
| BTV Core | 172.16.10.0 | 255.255.255.0 | /24 |
| BTV Users | 172.16.5.0 | 255.255.255.0 | /24 |
| BVT Data Center | 172.16.6.0 | 255.255.255.0 | /24 |
| MTL Network | 172.16.20.0 | 255.255.255.0 | /24 |


# 1. Configuring Interfaces

* Montreal is the simpler site, so start there
* The Montreal Switch is layer 2 only and needs no config
* Configure connected interfaces and make sure they can ping each other - don't worry about routing yet
* The BTV-DIST-MultiLayer Switch is the only device using VLANs!
   * Remember - on multi-layer switches, the IP is assigned to the VLAN not the interface
   * Ports need to be assigned to the correct vlan
* make sure you are able to ping adjacent interfaces before moving on

## Step 1: Montreal Router Interfaces
* In the cli configure the interfaces with the following commands: 
```
enable
conf t
interface se0/1/0
ip address 172.16.0.2 255.255.255.252
no shutdown
exit
interface fa0/0
ip address 172.16.20.1 255.255.255.0
no shutdown
end
```
## Step 2: BTV Router Interfaces
* In the cli configure the interfaces with the following commands: 
```
enable
configure terminal
interface fa0/0
ip address 172.16.10.1 255.255.255.0
no shutdown
exit
interface se0/0/0
ip address 172.16.0.1 255.255.255.252
clock rate 64000
no shutdown
exit
```

## Step 4: BVT-Multi-Layer-Switch
```
enable
configure terminal
vlan 5
name Users
vlan 6
name DataCenter
vlan 10
name Core
exit

interface fa0/1
switchport mode access
switchport access vlan 10
interface fa0/2
switchport mode access
switchport access vlan 5
interface fa0/3
switchport mode access
switchport access vlan 6
exit

interface vlan 10
ip address 172.16.10.2 255.255.255.0
no shutdown
interface vlan 5
ip address 172.16.5.1 255.255.255.0
no shutdown
interface vlan 6
ip address 172.16.6.1 255.255.255.0
no shutdown
exit
```

## 2. Configuring OSPF Routing

* We are using OSPF to build routing tables - no static routes are needed
* Remember - routing configuration is a multi-step process
   * Turn on routing (multi-layer switches only)
   * Create ospf instance
   * Configure instance to advertise all directly connected networks
   * OSPF config uses wildcard notation for subnet masks


* All laptops should be able to ping each other



# Submit:

### Screenshot of  "sh ip route" on BTV-Router ❌ 
### Screenshot of "sh ip route" on MTL-Router ❌
### Screenshot of User Laptop pinging Montreal Laptop ❌
