## [Module 3](https://github.com/sophialevasseur/NET-330/wiki/Module-3)

# Instructions: 
* Remember how annoying it was to assign the IP addresses to all of the clients in Packet Tracer in the last lab...
* In this lab, you will configure a DHCP Server in Packet Tracer to assign IP's to laptops and workstations.
* Using your Packet Tracer file from the Lab Prep, do the following:

# Steps: 
## 1. Find and review your Subnet Table from Last Week's Lab
| VLAN | VLAN NAME | Hosts Needed | Network | Net Mask | Range | Router Address |
| - | - | - | - | - | - | - |
| 200 | Stu-Wireless | 1024 | 10.23.0.0 | /21 | 10.23.0.1 - 10.23.7.254 | 10.23.0.1 |
| 210 | Fs Wireless | 650 | 10.23.8.0 | /22 | 10.23.8.1 - 10.23.11.254 | 10.23.8.1 |
| 110 | Student | 450 | 10.23.12.0 | /23 | 10.23.12.1 - 10.23.13.254 | 10.23.12.1 |
| 1 | Management | 250 | 10.23.14.0 | /24 | 10.23.14.1 - 10.23.14.254 | 10.23.14.1 |
| 100 | Fac Staff | 200 | 10.23.15.0 | /24 | 10.23.15.1 - 10.23.15.254 | 10.23.15.1 |
| 140 | Stulab2 | 65 | 10.23.16.0 | /25 | 10.23.16.1 - 10.23.16.126 | 10.23.16.1 |
| 130 | Stulab1 | 35 | 10.23.16.128 | /26 | 10.23.16.129 - 10.23.16.190 | 10.23.16.129 |

## 2. Configure the DHCP Server
1. Rename the generic server you enabled in the Lab Prep to DHCP-01

***
<img width="360" height="173" alt="image" src="https://github.com/user-attachments/assets/aafbc137-4553-4eac-9c3b-9b0c87ead89c" />

***

2. Go to the Services tab and enable DHCP

***
<img width="523" height="171" alt="image" src="https://github.com/user-attachments/assets/4004d65c-e749-4f95-a24b-23d7f7a2bc83" />

***

3. Change the Start Address of serverPool to 100 in the last octet
   * serverPool is the Default Pool and cannot be removed. 
   * You will use this pool for VLAN 1 Management

***
<img width="525" height="302" alt="image" src="https://github.com/user-attachments/assets/c2ec7bad-7ea8-49db-91a2-abacdb63490b" />

***

4. Create a Pool for each of your FacStaff, Student, Lab1, and Lab2 VLANs
   1. Default gateway is the router address for that VLAN (e.g. FacStaff, Student...)
   2. Leave DNS at 0.0.0.0
   3. Start IP address -the first IP that you want to assign (I suggest starting at 20,50, or 100)
   4. Subnet Mask for that VLAN- get this correct!
   5. Maximum Users - set this close to the requirements in your Subnet Table
   6. TFTP leave at 0.0.0.0

_**FACSTAFF:**_
***
<img width="517" height="323" alt="image" src="https://github.com/user-attachments/assets/91bb89f7-9cf1-4470-af98-563ec87339fa" />

***

_**STUDENT:**_
***
<img width="525" height="346" alt="image" src="https://github.com/user-attachments/assets/9fe47e47-54a7-4ad7-8efc-19d54ce1a8d1" />

***

_**LAB1:**_
***
<img width="521" height="326" alt="image" src="https://github.com/user-attachments/assets/d4b2f058-f89d-4e68-b308-1b27ada0fdd5" />

***

_**LAB2:**_
***
<img width="526" height="317" alt="image" src="https://github.com/user-attachments/assets/55bed9d4-2482-4b43-9207-24eb632ca57e" />

***

## 3. Test your DHCP Server
1. Add a workstation directly to East-Core-Switch on VLAN1 (use FA0/4 or other open interface)
2. Workstation should be able to get an IP address from the DHCP server (look at IP Configuration) -you can also try ipconfig /renew from the command line

***
<img width="332" height="359" alt="image" src="https://github.com/user-attachments/assets/727640aa-758e-4b1c-9255-6f4d140a9a71" />

***

## 4. Configure DHCP Relay
1. East-Core-Switch is the router for your VLANs. Remember - DHCP requests are broadcasts and cannot cross a  router without help!
2. To get DHCP broadcasts from your user VLANs (100, 110, 130, 140), you need to tell the router to forward them to your DHCP server. 
3. This is done with the "ip helper-address" vlan interface configuration
   * On East-Core-Switch, go into the interface configuration for FacStaff VLAN 100 (config t, interface vlan 100)
   * Use "ip helper-address" to provide the IP address of the DHCP server
   * Repeat steps for each user vlan
4. In the CLI run the following commands: 
   * East-Core-Switch> `enable`
   * East-Core-Switch# `configure terminal`
   * East-Core-Switch(config)# `interface vlan 100`
   * East-Core-Switch(config-if)# `ip helper-address 10.23.14.2` [DHCP server IP]
   * East-Core-Switch(config-if)# `exit`

***
<img width="347" height="205" alt="image" src="https://github.com/user-attachments/assets/6d9f7af2-2c55-40cd-8617-33908e473288" />

***

## 5. Configure Clients to use DHCP
1. Go into the configuration on your Admin, Student, and Lab Workstations, Laptops and change the Gateway from static to DHCP
2. Your devices should get DHCP addresses

***
<img width="520" height="194" alt="image" src="https://github.com/user-attachments/assets/2ee72744-28fd-4a44-9669-4c1fc8eaae1c" />

***

3. All of your systems should be able to ping each other.

***
<img width="573" height="311" alt="image" src="https://github.com/user-attachments/assets/7538247d-28ac-4192-bc70-453ea4436c0f" />

***

4. When complete - submit your Packet Tracer file

