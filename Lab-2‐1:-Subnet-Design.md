## [Module 2](https://github.com/sophialevasseur/NET-330/wiki/Module-2)
* Class lab to Design Network for a School and Build in Packet Tracer.
* For this lab, your assigned network is: 10.9.0.0/16 where x is the number of the day you were born.

| VLAN | VLAN NAME | Hosts Needed | Network | Net Mask | Range | Router Address |
| - | - | - | - | - | - | - |
| 200 | Stu-Wireless | 1024 | 10.23.0.0 | /21 | 10.23.0.1 - 10.23.7.254 | 10.23.0.1 |
| 210 | Fs Wireless | 650 | 10.23.8.0 | /22 | 10.23.8.1 - 10.23.11.254 | 10.23.8.1 |
| 110 | Student | 450 | 10.23.12.0 | /23 | 10.23.12.1 - 10.23.13.254 | 10.23.12.1 |
| 1 | Management | 250 | 10.23.14.0 | /24 | 10.23.14.1 - 10.23.14.254 | 10.23.14.1 |
| 100 | Fac Staff | 200 | 10.23.15.0 | /24 | 10.23.15.1 - 10.23.15.254 | 10.23.15.1 |
| 140 | Stulab2 | 65 | 10.23.16.0 | /25 | 10.23.16.1 - 10.23.16.126 | 10.23.16.1 |
| 130 | Stulab1 | 35 | 10.23.16.128 | /26 | 10.23.16.129 - 10.23.16.190 | 10.23.16.129 |

## Start Building Network in Packet Tracer
* Once your address design is approved, start configuring the network as started in the following Packet Tracer File
## 1. Edge Configuration - use the following guidelines: **Configure Edge Switches**

* Add vlans to the vlan database
   * 100 (Facstaff) and 110 (student) to all
   * 130 (Lab1) in East-02 switch only
   * 140 (Lab2) in West-02 switch only
***
<img width="580" height="416" alt="image" src="https://github.com/user-attachments/assets/882bc74c-4d35-4f38-998d-e3a5cd0be448" />

***

* All edge switches assigned VLAN 100 (FacStaff) on ports 4-12 
* All edge switches assigned VLAN 110 (Student) on ports 13-20
* East-Edge-02 assigned VLAN 130 (Lab1) on ports 21-24
* West-Edge-02 assigned VLAN 140 (Lab2) on ports 21-24


* Useful Commands:
    > `(config)interface range FastEthernet 0/x-y (let's you configure multiple ports at one time)`

    > `(config-if-range)switchport access vlan x (defines the vlan for all ports in the range)`

***
<img width="597" height="403" alt="image" src="https://github.com/user-attachments/assets/dbfd1bdc-abc2-41ca-abc6-4d50d28c37fa" />

***

* Configure End User Devices
   * Assign FacStaff PC's IP's from VLAN 100 (make sure netmask and gateway are correct)
   * Assign Student PC's IP's from VLAN 110
   * Assign Lab PC's appropriate IP's
* Connect Devices to Edge Switch
   * Connect devices with Copper to appropriate ports as previously assigned by vlan
* Verification that Step 1 is complete:
   * Ping devices on same vlan and same switch
   * Not able to ping different vlans or different switch

***
<img width="416" height="226" alt="image" src="https://github.com/user-attachments/assets/57294f4d-7526-45ea-b9ee-973f765f7ac1" />

***

## 2. Configure Trunking
* Configure trunk ports for Core switches
   * Add vlans 100, 110, 130, and 140 to the vlan database on Core Switches
   * Configure FastEthernet 0/1 and 0/2 as trunk ports for the appropriate vlans
   * Configure trunk ports for Edge switches
* Configure FastEthernet 0/1 as trunk port for the appropriate vlans

***
<img width="432" height="291" alt="image" src="https://github.com/user-attachments/assets/2cf0722d-b3d4-465a-b6aa-d374306b8381" />

***
<img width="603" height="419" alt="image" src="https://github.com/user-attachments/assets/77b7f42b-bcec-4bfb-84fe-573957f217e1" />

***


## 3. Connect Edge Switches to Core
   * Create Cross-over cable connection between edge switch and core switch trunk ports
* **Verification**: You should now be able to ping between two systems on the same VLAN on different switches

## 4. Enable Routing
* The Core Switches are multi-layer and can route
* We will use the EAST-Core Switch as the Router
* Enable routing on the the East-Core Switch
* Assign the router addresses from the table in step 1 to:
   * VLANs 100,110,130, 140 to East-Core

* Useful Commands:

> `(config)ip routing (turns on routing on multilayer switches)`

> `(config)interface vlan 100 (brings you into vlan interface config mode)`

> `(config-if)ip address 10.25.100.1 255.255.255.0 (set the ip address of 10.25.100.1 for vlan 100 on a routing switch)`

   * NOTE: This only needs to be set on the router-switch acting as the gateway for the vlan

***
<img width="581" height="271" alt="image" src="https://github.com/user-attachments/assets/4602c52d-777b-4469-ac68-e1d9a8ac5e5d" />

***


* Verification: You should now be able to ping between two systems on different VLANs in EAST 

## 5. Configure East-West Trunk
* Configure Gigabit Ethernet 0/1 on both East and West core switches as trunk ports for defined vlans
* Copper "cross-over" connector to connect those trunk ports

* **Verification**: You should be able to ping between all devices!

***
<img width="746" height="502" alt="image" src="https://github.com/user-attachments/assets/0dd46ffe-ab84-4eeb-8960-146cf55fd979" />

***

* LAB Submission: Working Packet Tracer File
