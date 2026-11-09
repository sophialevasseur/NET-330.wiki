## [Module 15](https://github.com/sophialevasseur/NET-330/wiki/Module-15)

### NET 330 - Final Design Project Part 1

For this final project, you will design a network for a hospital with a main campus and two remote community hospitals. 

You will also create an emulation of that network in Packet Tracer with a working configuration.

# IT IS ONLY NECESSARY TO IMPLEMENT THE MAIN CAMPUS

### Scenario:

You have been contracted to design a network for a new medical center.  You have been provided with the following information:

### Facilities:
* Main Campus Hospital:  
   * 3 buildings, East, Central, and West
   * Each of the 3 buildings has a distribution switch/router
   * The Data Center is in Central
   * A Border router on Central connects Main Campus to the Internet/ISP
   * A Core Switch in Central connects the Main Campus Distribution Routers and the Main Campus Border Router
* Community Hospital South
   * 1 Building
   * Has one multi-layer switch acting as a border and distribution router
   * Has edge switches
* Community Hospital North
   * 1 Building
   * Has one multi-layer switch acting as a border and distribution router
   * Has edge switches

<img width="362" height="225" alt="image" src="https://github.com/user-attachments/assets/98a21ac1-53df-41e7-9199-58eeef76ead7" />

***

### VLANs/IP Addressing

The Hospital organization is assigned the following public IP networks used to connect to the ISP

   * **Main**: 152.16.10.0/24
   * **South**: 212.232.16.0/24
   * **North**: 89.25.202.0/24

The Private Addressing space of 172.16.0.0/16 will be used for all internal VLANs.

* Main Campus VLANs
   * All internal VLANs use Private Addressing
   * A Backbone VLAN for the Distribution Routers (150 IPs)
   * A clinic vlan  trunked between buildings (need 600 IP's)
   * A guest vlan trunked between buildings (need 600 IP's)
   * A shared (trunked) vlan for building controls in each building (need 400 IP's)
   * A Psych vlan in East (150 IPs - East Distribution Router is the Gateway)
   * A Counseling vlan in West (150 IPs - West Disctribution Router is the Gateway)
   * Data Center VLANs in Central 
      * Production Servers (150 IPs)
      * Development Servers (150 IPs)
      * Health Record Servers (150 IPs)
   * NOTE: Central Distribution Router is the Gateway for all VLANs except Psych (East) and Counseling (West)
* South VLANs
   * All internal VLANs use Private Addressing
   * A clinic vlan (150 IPs)
   * A guest vlan (150 IPs)
   * A building control vlan (150 IPs)
* North VLANs
   * All internal VLANs use Private Addressing
   * A clinic vlan (150 IPs)
   * A guest vlan (150 IPs)
   * A building control vlan (150 IPs)

# Assignment for Part 1:

1. Create a Subnet/VLAN table for all internal networks in Main (East, West, Central), South, and North that includes:
* VLAN ID
* VLAN Name
* Network Address
* Subnet Mask
* Default Gateway
* Submit Table


Create a network design in Packet Tracer that includes:
Main Campus (all 3 buildings/Distribution Areas), North, South
Main Campus Border Router(Cisco 2911)
Main Campus Distribution Routers/Switches (Cisco 3560 Multi-Layer Switch)
Main Campus Core Switch (Cisco 2960)
North and South combined Border/Distribution Router (Cisco 3560 Multi-Layer Switch)
Edge switches (Cisco 2960)
1 each in West-Main, East-Main, North, and South
2 in Central-Main: 1 for the building users, and 1 for the Data Center
ISP Router (Cisco 2911)







