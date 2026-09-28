## [Module 5](https://github.com/sophialevasseur/NET-330/wiki/Module-5)

# 🌲I. Design🌲

## 🌹1. Plan you IP Address/Subnet scheme🌹
* You will use 10.20.0.0/16 as your base network
* Create a table for your IP subnets that includes
   * Network Address, Subnet Mask, VLAN ID, Host Ranges, Default Gateway (Router) and DHCP pool ranges
* You need to include the following subnets:
   * Default Subnet (VLAN 1) used for networking services such as DHCP and DNS (150 IP's)
   * "Clinic" VLAN used for Dr.'s and Nurses (300 IP's)
   * "Visitor" VLAN used by patients and guests (300 IP's)
   * "Office" VLAN used for administrative staff (300 IP's)
   * "Counseling" VLAN used by mental health practice (150 IPs)
### **SUBMIT**: Subnet Table ✅

| VLAN Name | Network Address | Subnet Mask | CIDR Notation | VLAN ID | Host Ranges | Default Gateway (Router) | DHCP pool ranges | 
| - | - | - | - | - | - |  - | - |
| Clinic | 10.20.0.0 | 255.255.254.0 | /23 | 100 | 10.20.0.1 - 10.20.1.254 |  10.20.0.1 | 10.20.1.100 - 10.20.1.150 |
| Visitor | 10.20.2.0 | 255.255.254.0 | /23 | 110 | 10.20.2.1 - 10.20.3.254 |  10.20.2.1 | 10.20.3.100 - 10.20.3.150 |
| Office | 10.20.4.0 | 255.255.254.0 | /23 | 120 | 10.20.4.1 - 10.20.5.254 |  10.20.4.1 | 10.20.5.100 - 10.20.5.150 |
| Counceling | 10.20.6.0 | 255.255.255.0 | /24 | 130 | 10.20.6.1 - 10.20.6.254 | 10.20.6.1 | 10.20.6.100 - 10.20.6.150 |
| Default | 10.20.7.0 | 255.255.255.0 | /24 | 1 | 10.20.7.1 - 10.20.7.254 | 10.20.7.1 | 10.20.7.100 - 10.20.7.150 |

## 🌹2. Design the network in Packet Tracer🌹

* Create Border, Distribution, Core, and Edge boundaries
* Edge: North Wing switch, South Wing switch, and Counseling Center switch (South Wing):
   * use 2960's
* Core: North-Core, South-Core, and Data-Center-Core switches
   * use 2960's
   * Add 2 servers to the core - one will be for DNS and one for DHCP
* Border/Distribution: Hospital Router (Use 3650 Multilayer Switch)
### **SUBMIT**: Screenshot of Packet Tracer Workspace ✅ 
<img width="569" height="430" alt="image" src="https://github.com/user-attachments/assets/8764cf15-aa84-4e82-901d-6442dfde9713" />

# 🌲II. Build🌲
**Use the 3650 MLS for encapsulation to work**
## 🌹1. Configure Hospital Router🌹

### ⚡1. Enable Routing⚡
   * `enable`
   * `conf t`
   * `hostname Hospital-Router`
   * `ip routing`
   * `end`
   * `write memory`
<img width="344" height="148" alt="image" src="https://github.com/user-attachments/assets/320364f4-0119-4d2b-91ed-252b0e0d7233" />

***


### ⚡2. Add VLANs to Router⚡
   * `vlan VLANNUMBERHERE`
   * `name VLANNAMEHERE`
<img width="349" height="64" alt="image" src="https://github.com/user-attachments/assets/71b5875d-1156-4ee9-b652-9fc57cfc4866" />

***


### ⚡3. Add IP addresses to VLAN interfaces⚡
* **Remember VLAN 1 will be "down" by default  on the Router - so need to use the "no shutdown" command**
   * `interface vlan VLANNUMBERHERE`
   * `ip address IPADDRESS SUBNETMASK`
   * `no shutdown`
<img width="324" height="85" alt="image" src="https://github.com/user-attachments/assets/1a88bf1e-cf72-4d39-8941-30d2e76f5a08" />

***


### 4.⚡Configure trunk ports to connect to core switches⚡
   * `conf t`
   * `interface gigabitethernet 0/1`
   * `switchport trunk encapsulation dot1q`
   * `switchport mode trunk`
<img width="351" height="133" alt="image" src="https://github.com/user-attachments/assets/96f5ca35-e97a-4972-97c8-b5df80ba652d" />

***


## 🌹2. Configure North-Core Switch🌹 
### ⚡Add VLANS & Configure Trunk Ports⚡ 
   * `enable`
   * `conf t`
   * `hostname North-Core`
   * `ip routing`
   * `end`
   * `write memory`
   * `vlan VLANNUMBERHERE`
   * `name VLANNAMEHERE`
   * `interface vlan VLANNUMBERHERE`
   * `ip address IPADDRESS SUBNETMASK`
   * `no shutdown`
   * `conf t`
   * `interface gigabitethernet 0/1`
   * `switchport trunk encapsulation dot1q`
   * `switchport mode trunk`
<img width="331" height="338" alt="image" src="https://github.com/user-attachments/assets/a5207fa8-6751-4fed-a39e-d9add66dea96" />


## 🌹3. Configure North Wing Edge Switch🌹

### ⚡Assign 6 ports to Clinic⚡
   * East-Core-Switch> `enable`
   * East-Core-Switch# `configure terminal`
   * East-Core-Switch(config)# `interface range fastEthernet 0/1-6`
   * East-Core-Switch(config-if)# `switchport mode access`
   * East-Core-Switch(config-if)# `switchport access vlan 100`
   * East-Core-Switch(config-if)# `no shutdown`
   * East-Core-Switch(config-if)# `exit`
<img width="326" height="86" alt="image" src="https://github.com/user-attachments/assets/c9fd9864-9fb5-4656-86e2-609746026fdf" />

### ⚡Assign 4 ports to Visitor⚡
   * East-Core-Switch> `enable`
   * East-Core-Switch# `configure terminal`
   * East-Core-Switch(config)# `interface range fastEthernet 0/7-10`
   * East-Core-Switch(config-if)# `switchport mode access`
   * East-Core-Switch(config-if)# `switchport access vlan 110`
   * East-Core-Switch(config-if)# `no shutdown`
   * East-Core-Switch(config-if)# `exit`
<img width="335" height="79" alt="image" src="https://github.com/user-attachments/assets/01f89d4f-ce9c-4f82-9f8e-a274ecc4ff55" />


### ⚡Assign 6 ports to Office⚡
   * East-Core-Switch> `enable`
   * East-Core-Switch# `configure terminal`
   * East-Core-Switch(config)# `interface range fastEthernet 0/11-16`
   * East-Core-Switch(config-if)# `switchport mode access`
   * East-Core-Switch(config-if)# `switchport access vlan 120`
   * East-Core-Switch(config-if)# `no shutdown`
   * East-Core-Switch(config-if)# `exit`
<img width="347" height="77" alt="image" src="https://github.com/user-attachments/assets/e4819306-230b-4552-8ad6-ef00fd27c83f" />


### ⚡Configure trunk port to connect core switch⚡
   * `conf t`
   * `interface gigabitethernet 0/1`
   * `switchport trunk encapsulation dot1q`
   * `switchport mode trunk`

## 🌹4. Configure Data-Center-Core switch🌹

### ⚡Only uses VLAN 1 (so minimal config required)⚡
   * `enable`
   * `conf t`
   * `hostname Data-Center-Core`
   * `ip routing`
   * `end`
   * `write memory`
   * `vlan 1`
   * `name Default`
   * `interface vlan 1`
   * `ip address 10.20.7.1 255.255.255.0`

### ⚡Connect Data-Center-Core to Router (Trunk not required on either side)⚡
**Use a coper-straight-through cable for connections**

## 🌹5. Configure DHCP Server🌹

### ⚡Assign DHCP server proper address⚡
* **DHCP**
   * Default Gateway: 10.20.7.1
   * Server IP: 10.20.7.10
   * Subnet: 255.255.255.0
* Rename server to DHCP-01

### ⚡Create DHCP pools for the client VLANs
**Remember to turn DHCP Service "On" in the PT services window**
* Go to the Services tab and enable DHCP
<img width="530" height="329" alt="image" src="https://github.com/user-attachments/assets/553a090d-02a6-4c62-9ceb-c9199cbc503b" />

***

* Change the Start Address of serverPool to 100 in the last octet
   * serverPool is the Default Pool and cannot be removed.
   * You will use this pool for VLAN 1 Management.
* Create a Pool for each of your VLANs
   * Default gateway 
   * Leave DNS at 0.0.0.0
   * Start IP address -the first IP that you want to assign (I suggest starting at 20,50, or 100)
   * Subnet Mask for that VLAN- get this correct!
   * Maximum Users - set this close to the requirements in your Subnet Table
   * TFTP leave at 0.0.0.0

* Connect server to Data Center Core switch
* To get DHCP working - don't forget "Helper"
   * Router(config)# `interface vlan 100`
   * Hospital-Router(config-if)# `ip helper-address 10.20.7.10`

   * Hospital-Router(config)# `interface vlan 110`
   * Hospital-Router(config-if)# `ip helper-address 10.20.7.10`

   * Hospital-Router(config)# `interface vlan 120`
   * Hospital-Router(config-if)# `ip helper-address 10.20.7.10`

   * Hospital-Router(config)# `interface vlan 130`
   * Hospital-Router(config-if)# `ip helper-address 10.20.7.10`
<img width="351" height="149" alt="image" src="https://github.com/user-attachments/assets/7802f93e-727b-49dc-b275-22c30eca0ac2" />


### SUBMISSION: Screenshot of a PC with proper DHCP address (config page in PT) ✅ 
<img width="359" height="314" alt="image" src="https://github.com/user-attachments/assets/9ab01895-1b3a-4f72-b14b-f63c5ac5ef7f" />

### SUBMISSION Screenshot of PC's on different subnets pinging one another ❌

## 🌹6. Configure clients in North Wing Edge🌹

* You should now have DHCP working so it should be easy
* Make sure connecting to the correct ports for the VLAN
### SCREENSHOT: North PC pinging South PC ❌  

## 7. 🌹Configure DNS🌹

### ⚡Assign appropriate IP address to the DNS server⚡
### ⚡Connect to Data-Center-Core⚡
### ⚡Enable DNS services⚡
### ⚡Create A Records for your two servers⚡
   * ns.station-number-word.com (e.g. ns.twelve.com)
   * dhcp.station-number-word.com (e.g. dhcp.twelve.com)
### ⚡Update DHCP server to assign DNS server to clients⚡
** Verify that clients can resolve server IP's** 
SUBMIT: Screenshot of successful DNS resolution
