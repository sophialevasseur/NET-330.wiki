## [FA2022-Final Project Part 2](https://github.com/sophialevasseur/NET-330/wiki/Module-15)

# End Goal: 
At the conclusion of Part 1, you have designed and started configuring the Hospital Network in Packet Tracer.  For Part 2 of the assignment, you will:

* Configure DHCP for Main, North, and South
* Configure Routing through the ISP
* Configure Static NAT to map public IP's to internal servers
* Configure PAT to all workstations to communicate on the Internet

<img width="765" height="485" alt="image" src="https://github.com/user-attachments/assets/ece29806-7c33-438d-a457-cbc869d6f42d" />

## 1. Configure DHCP for Main, North, and South
* Main: Add a server to the Central-Data Center-Production server VLAN
   * Assign the server an IP address on that VLAN
   * Update the default pool to include addresses from the Backbone VLAN
   * Add pools for all other Central VLANs
   * Add helper address to all router configurations
   * Workstations must be able to get IPs from proper pool
* North: Add a server to the North-Clinic VLAN
   * Assign the server an IP address on that VLAN
   * Update the default pool for North-Clinic VLAN
   * Add a pool for the North-Guest VLAN
   * Workstations must be able to get IPs from proper pool
* South: same steps as North

### [DHCP Config](https://github.com/sophialevasseur/NET-330/wiki/DHCP-Config)

***

## 2. Configure routing through ISP
* The Main Campus Border Router should have a connection to the ISP Router
* The North and South Border/Distribution Router should have connections to the ISP Router
* The Border routers should be able to ping the ISP router on their shared network
   * Main: 152.16.10.0/24
   * South: 212.232.16.0/24
   * North: 89.25.202.0/24
* Configure default routes on the border routers to send traffic to ISP router
   * ip route 0.0.0.0 0.0.0.0 ip-address-of-ISP-router-on-shared-network
* If correct, should be able to ping public IPs between border routers

### [Configure Routing through ISP](https://github.com/sophialevasseur/NET-330/wiki/Configure-Routing-through-ISP)

***

## 3. Configure Static NAT to map Public IPs to internal servers
* Add another server to Main-Central-Data-Center-Production VLAN and assign appropriate IP address
* Configure Static NAT on Main Border Router to map a Main Campus IP to the new server

### [Configure NAT](https://github.com/sophialevasseur/NET-330/wiki/Configure-NAT)

***

## 4. Configure PAT for Main, North, and South clients
* Configure PAT on the 3 border routers to allow internal private address workstations to access external addresses
* Hint #1: For access-list, you do not need to include every subnet and can use 172.16.0.0/16 to represent all internal networks
* Hint #2: Multilayer switches cannot have physical interfaces set as incoming or outgoing interfaces, but their logical interfaces can! You'll want to set your VLAN interfaces for Clinic/Guest/Building Control as incoming, set the public IP for the switch on VLAN 1 (don't forget "no shutdown"), and make the VLAN 1 interface the outgoing one.

### [Configure PAT](https://github.com/sophialevasseur/NET-330/wiki/Configure-PAT)

***

## 5. If Static NAT and PAT are successful, a North or South workstation should be able to access the web page on the new server using the assigned Public IP address

### North PC reaches web server on main
<img width="374" height="206" alt="image" src="https://github.com/user-attachments/assets/0338ad18-6f90-4890-89aa-f13fadc46098" />


### South PC reaches web server on main
<img width="331" height="193" alt="image" src="https://github.com/user-attachments/assets/a979abda-83a1-4e88-be4a-5b3abe4db71f" />




