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

### West-Clinc
***
<img width="676" height="594" alt="image" src="https://github.com/user-attachments/assets/e87d3b3a-5933-4197-b26d-69be26b88c88" />

***

### West-Admin
***
<img width="416" height="204" alt="image" src="https://github.com/user-attachments/assets/e70e1e6a-bead-426a-a3cd-feb963f8180f" />

***

### Central-Clinic
***
<img width="442" height="275" alt="image" src="https://github.com/user-attachments/assets/3cb884fb-2d26-453d-8d90-1bd20cd8296c" />

***
### Central-Admin
*** 
<img width="437" height="208" alt="image" src="https://github.com/user-attachments/assets/32fbcb12-dd06-4696-9320-a430c0f8ef1c" />

***

### East-Clinic
***
<img width="428" height="260" alt="image" src="https://github.com/user-attachments/assets/b177c4cc-caf7-4e53-8df7-ed56509ccfed" />

***

### East-Admin
*** 
<img width="416" height="211" alt="image" src="https://github.com/user-attachments/assets/d7bb032f-b9f3-48c5-a71e-1813a19a9241" />

***
## 4. Configure North and South edge switches
1. Set hostname to proper name (e.g. “hostname North-West-Wing-SW”)
2. Define appropriate VLANs
3. Assign access ports so that there are interfaces for both VLANs on switch
4. Configure Trunk Ports
5. Save Configuration

### West Clinic
***
<img width="519" height="148" alt="image" src="https://github.com/user-attachments/assets/fd6ab79f-4178-4269-80c5-47f375b2db20" />

***
### West-Admin
***
<img width="523" height="277" alt="image" src="https://github.com/user-attachments/assets/8b938dd2-70e3-43de-9165-5e24a31e16e0" />

***

### Central-Clinic
***
<img width="536" height="201" alt="image" src="https://github.com/user-attachments/assets/e7e42177-f6be-48b0-acb6-d80017dd229b" />

***
### Central-Admin
*** 
<img width="527" height="325" alt="image" src="https://github.com/user-attachments/assets/a6c0ec0a-03d8-40eb-b2d0-f6df567b4055" />

***

### East-Clinic
***
<img width="520" height="380" alt="image" src="https://github.com/user-attachments/assets/9016bf82-da54-4b09-982d-daadef769632" />

***

### East-Admin
*** 
<img width="522" height="429" alt="image" src="https://github.com/user-attachments/assets/cb139af0-2d87-4e93-886e-2573af581d22" />

***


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


