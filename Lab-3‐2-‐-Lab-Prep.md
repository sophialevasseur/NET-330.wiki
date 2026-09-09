## [Module 3](https://github.com/sophialevasseur/NET-330/wiki/Module-3)

* For this week's lab - you need to use your completed Packet Tracer file from Week 2 lab or use this [Lab Starter File](https://champlain.instructure.com/courses/2682564/files/407188693/download?wrap=1)

***
<img width="636" height="320" alt="image" src="https://github.com/user-attachments/assets/c8f25cd4-1462-463e-82d5-7453986daf7b" />

***

# Steps
1. We will be adding a server directly to the East-Core-Switch on the Mgmt VLAN (vlan 1)

2. Using the "End Devices" objects, drag a Generic Server (3rd from left) to the left of the East Core Switch
***
<img width="255" height="197" alt="image" src="https://github.com/user-attachments/assets/df41a182-5f40-44b8-aecd-42e046111817" />

***

3. Give your server an IP address from your Mgmt VLAN subnet (I recommend 10.x.y.2) and set the Gateway to 10.x.y.1. Use "x.y." based on your VLAN Subnet table for the MGMT subnet.

   * **Default Gateway**: 10.23.14.1
   * **Server IP**: 10.23.14.2/24

4. Configure East-Core-Switch Fast Ethernet port 0/3 as an access port on VLAN 1
   * East-Core-Switch> `enable`
   * East-Core-Switch# `configure terminal`
   * East-Core-Switch(config)# `interface fastEthernet 0/3`
   * East-Core-Switch(config-if)# `switchport mode access`
   * East-Core-Switch(config-if)# `switchport access vlan 1`
   * East-Core-Switch(config-if)# `no shutdown`
   * East-Core-Switch(config-if)# `exit`

5. Assign an ip address from your Mgmt VLAN Subnet to East Core Switch (use 10.x.y.1) . Refer to your Tech Journal or Lab 2-1 for the proper commands.
   * East-Core-Switch# `configure terminal`
   * East-Core-Switch# `ip routing`
   * East-Core-Switch(config)# `interface vlan 1`
   * East-Core-Switch(config-if)# `ip address 10.23.14.1 255.255.255.0`
   * East-Core-Switch(config-if)# `no shutdown`
   * East-Core-Switch(config-if)# `exit`

***
<img width="401" height="143" alt="image" src="https://github.com/user-attachments/assets/2495ee4a-dfcf-4dc9-badf-68ff6ae17f45" />

***


Important NOTE: The MGMT VLAN is Vlan 1 - the default vlan on the switch.
The VLAN 1 interface is disabled (shutdown) by default.  From the VLAN 1 interface config in the CLI, you must issue the following command after you enter the IP address and mask:
no shutdown
6. Connect your server (F0) to East Core on F0/3.

7. You should be able to ping from your server to the router and other IP's on the network.

8. Submit screenshot of successful ping

***
<img width="308" height="208" alt="image" src="https://github.com/user-attachments/assets/3f27ff3b-c28e-48a4-ac41-b04fd4c1f3df" />
