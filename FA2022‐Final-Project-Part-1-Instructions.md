## [Module 15](https://github.com/sophialevasseur/NET-330/wiki/Module-15)

### NET 330 - Final Design Project Part 1

## [Project Details](https://github.com/sophialevasseur/NET-330/wiki/Project-Details)

# Assignment for Part 1:

## 1. Create a Subnet/VLAN table for all internal networks in Main (East, West, Central), South, and North that includes:
* VLAN ID
* VLAN Name
* Network Address
* Subnet Mask
* Default Gateway
* Submit Table

| VLAN ID | VLAN Name | Network | Subnet Mask | Default Gateway |
| -- | -- | -- | -- | -- |
| 10 | Backbone | 172.16.10.0/24 | 255.255.255.0 | 172.16.0.1 |
| 20 | Clinic | 172.16.0.0/22 | 255.255.252.0 | 172.16.0.1 |
| 30 | Guest | 172.16.4.0/22 | 255.255.252.0 | 172.16.4.1 |
| 40 | Building-Control | 172.16.8.0/23 | 255.255.254.0 | 172.16.8.1 |
| 50 | Psych | 172.16.11.0/24 | 255.255.255.0 | 172.16.11.1 |
| 60 | Counseling | 172.16.12.0/24 | 255.255.255.0 | 172.16.12.1 |
| 70 | Production | 172.16.13.0/24 | 255.255.255.0 | 172.16.13.1  |
| 80 | Development | 172.16.14.0/24 | 255.255.255.0 | 172.16.14.1  |
| 90 | Health-Records | 172.16.15.0/24 | 255.255.255.0 | 172.16.15.1 |

## 2. Create a network design in Packet Tracer that includes:
* Main Campus (all 3 buildings/Distribution Areas), North, South
* Main Campus Border Router(Cisco 2911)
* Main Campus Distribution Routers/Switches (Cisco 3560 Multi-Layer Switch)
* Main Campus Core Switch (Cisco 2960)
* North and South combined Border/Distribution Router (Cisco 3560 Multi-Layer Switch)
* Edge switches (Cisco 2960)
   * 1 each in West-Main, East-Main, North, and South
   * 2 in Central-Main: 1 for the building users, and 1 for the Data Center
* ISP Router (Cisco 2911)

When complete, your network should look something like this (note that the ISP router is missing from the image):

### My Network: 
<img width="689" height="473" alt="image" src="https://github.com/user-attachments/assets/5e8a2248-ec95-4edb-b56c-2a81c687d554" />

***
# Connecting Devices: 
## 1. Connect devices with cables as required

### [Link to Cabling Chart Documentation...](https://github.com/sophialevasseur/NET-330/wiki/Cabling-Chart)

***

## 2. Configure IP address
* For routers
   * IP addresses on physical interfaces 
* For Multi-layer Switches (aka routing switches)
   * VLAN definitions (what VLANs will be on that switch)
      * Don't forget the Backbone VLAN for Central Campus Routers
   * IP address on the VLAN interfaces
* NOTE: Remember, every IP address can only be used once.  For router to router connections, make sure each side has a unique IP

### [Link to IP Configurations...](https://github.com/sophialevasseur/NET-330/wiki/IP-Configurations)

***

## 3. On the switches configure VLANS
* On Edge Switches
   * Define VLANs
   * Create some Access Ports for each VLAN
   * Configure trunk ports for the port connecting to the Distribution Router
* On Core Switch
   * Define VLANs
   * Configure Trunk Ports as required
* On Multi-Layer Switches
   * Configure Trunk Ports as required

### [Link to VLAN Configuration on Switches...](https://github.com/sophialevasseur/NET-330/wiki/VLAN-Configuration-on-Switches)

***

## 4. Main Campus OSPF
* Configure OSPF on the Main Campus routers (we will address North and South in Part 2)
* Use OSPF authentication
* Add workstations to:
   * Psych VLAN (East)
   * Counseling VLAN (West)
   * Clinic VLAN (Central)
   * Clinic VLAN (West)
   * Production Server VLAN (Central)
* Assign IP addresses from the VLAN to those workstations
* Confirm OSPF is working by pinging between VLANs
   * NOTE: "sh ip route" will show you the routing tables on the distribution routers.  

### [Link to OSPF Configuration on Main Campus...](https://github.com/sophialevasseur/NET-330/wiki/OSPF-Configuration-on-Main-Campus)

***

## [Verification and Whats working](https://github.com/sophialevasseur/NET-330/wiki/Verification-and-Whats-working)













