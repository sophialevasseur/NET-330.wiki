## [Module 4](https://github.com/sophialevasseur/NET-330/wiki/Module-4)

## Lab Prep
* For this lab, we will work in 4 groups - West, Central, Yonder, and East
* Each group will need:
   * 3 Cisco Switches (3750’s
      * 3 Power Cables
      * 1 Console Cable
   * 4 Ethernet Cables
   * 3 Workstations
      * 1 to Console into switches and have Canvas/Lab materials
      * 2 to boot to kali with USB tokens - they will be your Clinic and Admin PCs
   * Each student - something to take notes with.  You will need to submit your own brief write up on the lab

## Lab Goals
* Build the following with each group responsible for a Distribution Area (West, Central, East)

***
<img width="480" height="299" alt="image" src="https://github.com/user-attachments/assets/916324e6-cbf8-4fa8-a6f0-7efb68a76ba5" />

***

## VLAN Assignments

| VLAN Name | VLAN # | Net/Mask | Default Gateway |
-- | -- | -- | --
West Clinic | 100 | 192.168.10.0/24 | 192.168.10.1
West Admin | 110 | 192.168.11.0/24 | 192.168.11.1
Central Clinic | 200 | 192.168.20.0/24 | 192.168.20.1
Central Admin | 210 | 192.168.21.0/24 | 192.168.21.1
East Clinic | 300 | 192.168.30.0/24 | 192.168.30.1
East Admin | 310 | 192.168.31.0/24 | 192.168.31.1
Yonder Clinic | 400 | 192.168.40.0/24 | 192.168.40.1
Yonder Admin | 410 | 192.168.41.0/24 | 192.168.41.1
Backbone (future) | 50 | 192.168.50.0/24 |  

# Major Steps
1. Take your own notes throughout - these will be submitted and can be copied to your Tech Journal later
2. You may need to remove the current config on switches from prior labs
   * To delete the current config, the command is “write erase”
   * Then “reload” to reboot switch
   * NOTE: This will not delete the VLAN database so you may need to clean that up with vlan commands

## 3. Configure your group’s MLS (MultiLayer Switch)
1. Set hostname to proper name (e.g. “hostname West-MLS”)
* In the CLI Enter privileged EXEC mode by typing `enable`
* Enter global configuration mode by typing `configure terminal` OR `conf t`
* Set the hostname using the hostname command followed by your desired name
   * `hostname NEWHOSTNAMEHERE`
2. Needs layer 3 (ip routing)
* In your CLI ensure you are in config mode, look at previous steps if not
* By default, multilayer switches operate at Layer 2 and have IP routing disabled, so we need to enable it. 
   * `ip routing`
3. Define appropriate VLANs (no GUI - so need to do from CLI)
* You will first need to create the VLAN: 
   * `vlan VLANNUMBERHERE`
   * `name VLANNAMEHERE`
4. Create appropriate VLAN interfaces to act as the default gateway for the Distribution Area VLANs
* You will then create and configure the SVI
   * `interface vlan VLANNUMBERHERE`
   * `ip address IPADDRESS SUBNETMASK`
   * `no shutdown`
5. Configure trunk ports to the edge switches
* Before setting switchport trunk mode, you need to configure the “encapsulation” 
* On each trunk port, “switchport trunk encapsulation dot1q”
   * This defines how the packets are “tagged”
* Enter config mode - `conf t`
* Select the interface you want to configure as a trunk:
   * `interface gigabitethernet 0/1`
* Since we are doing this lab on packet tracer we do not need to worry about encapsulation but the command is below for future reference: 
   * `switchport trunk encapsulation dot1q`
* Set the port mode: 
   * `switchport mode trunk`

* Save Configuration
## 4. Configure North and South edge switches
   * Set hostname to proper name (e.g. “hostname North-West-Wing-SW”)
   * Define appropriate VLANs
   * Assign access ports so that there are interfaces for both VLANs on switch
   * Configure Trunk Ports
   * Save Configuration
## 5. Attach PC’s to edge switches
   * Use Foster workstations booted to Kali
   * Set the proper IP and Subnet Mask
## 6. Deliverable - Clinic PC on North can ping Admin PC on South
   * Screenshot/Photo
## 7. Deliverable - Notes
   * How to Console into Switch
   * Any new Cisco configuration commands you learned (e.g. hostname, trunking, adding vlans…)
   * Any troubleshooting/issues you ran into and how they resolved
   * Can add to Tech Journal


