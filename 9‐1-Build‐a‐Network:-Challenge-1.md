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
hostname MTL-Router
interface se0/1/0
ip address 172.16.0.2 255.255.255.252
no shutdown
exit
interface fa0/0
ip address 172.16.20.1 255.255.255.0
no shutdown
end
```
<img width="501" height="422" alt="image" src="https://github.com/user-attachments/assets/39c13d3f-55df-4ac0-b7cd-79c7e041b7b8" />

## Step 2: BTV Router Interfaces
* In the cli configure the interfaces with the following commands: 
```
enable
conf t
hostname BTV-Router
interface fa0/0
ip address 172.16.10.1 255.255.255.0
no shutdown
exit
interface se0/0/0
ip address 172.16.0.1 255.255.255.252
no shutdown
exit
```
<img width="616" height="388" alt="image" src="https://github.com/user-attachments/assets/742e1732-e56a-46bb-ac2c-a67db7871f9b" />

## Step 4: BVT-Multi-Layer-Switch
```
enable
conf t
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
interface fa0/6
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
<img width="474" height="246" alt="image" src="https://github.com/user-attachments/assets/6c83d69f-e9a5-407c-820b-9f3a31e2182e" />

***
<img width="400" height="201" alt="image" src="https://github.com/user-attachments/assets/1efc1f1b-e5d6-4f84-aa59-be9ab37317d4" />

***
<img width="575" height="350" alt="image" src="https://github.com/user-attachments/assets/b568e5b8-af4b-4816-a934-8d2424954785" />


# 2. Configuring OSPF Routing

* We are using OSPF to build routing tables - no static routes are needed
* Remember - routing configuration is a multi-step process
   * Turn on routing (multi-layer switches only)
   * Create ospf instance
   * Configure instance to advertise all directly connected networks
   * OSPF config uses wildcard notation for subnet masks

* All laptops should be able to ping each other

## BTV-Router
```
enable
conf t
router ospf 1
network 172.16.0.0 0.0.0.3 area 0
network 172.16.10.0 0.0.0.255 area 0
exit
```
<img width="475" height="143" alt="image" src="https://github.com/user-attachments/assets/14178591-bf71-4822-923d-48f03b1ddf75" />


## MTL-Router
```
enable
conf t
ip routing
router ospf 1
network 172.16.10.0 0.0.0.255 area 0
network 172.16.5.0 0.0.0.255 area 0
network 172.16.6.0 0.0.0.255 area 0
end
```
<img width="476" height="162" alt="image" src="https://github.com/user-attachments/assets/20b00ef1-9905-47cb-92eb-e44e054318f5" />


## BTV-MTL-Switch
```
enable
conf t
ip routing
router ospf 1
network 172.16.10.0 0.0.0.255 area 0
network 172.16.5.0 0.0.0.255 area 0
network 172.16.6.0 0.0.0.255 area 0
end
```
<img width="620" height="254" alt="image" src="https://github.com/user-attachments/assets/c7ede7ca-2c0d-4415-8d86-30ce99eaaeff" />

# Submit:

### Screenshot of  "sh ip route" on BTV-Router ✅ 
<img width="607" height="273" alt="image" src="https://github.com/user-attachments/assets/c5218764-401f-4f43-bb3e-5606e4f07bc6" />

### Screenshot of "sh ip route" on MTL-Router ✅
<img width="640" height="296" alt="image" src="https://github.com/user-attachments/assets/ea56183a-5acb-4bf6-b411-32f8866bc066" />

### Screenshot of User Laptop pinging Montreal Laptop ✅ 
<img width="485" height="334" alt="image" src="https://github.com/user-attachments/assets/0105eec5-cd4a-40c4-a50b-476f51549ed9" />

