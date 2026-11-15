## [Module 11](https://github.com/sophialevasseur/NET-330/wiki/Module-11)

### IPv6 between 2 Sites: Class Lab
For this lab, we will be working with the scenario below:

<img width="539" height="217" alt="image" src="https://github.com/user-attachments/assets/514f0ba0-0d8e-4967-8df8-bae5b017bd81" />

### Goal: 
Successfully ping between an IPv6 host at Champlain and an IPv6 Host at Middlebury

### Guidelines:
1. 2620:E4:C000::/64 assigned prefix to Champlain College
2. 2001:1890:139D::/64 assigned prefix to Middlebury College
3. 1800:2200:185::/64 is the network used by the ISP, VTEL, to connect Champlain and Middlebury.

***

# Step I: Configure the Champlain College Router
1. Assign a General Prefix for the internal Champlain network.
* From config mode: "ipv6 general-prefix champ-pre ipv6_prefix_for_champlain"
   * In the above command,"champ-pre" can be any word, it basically names the prefix so you can refer to it later
   * The "ipv6_prefix_for_champlain" is in the format x:x:x:x::/64 using the address assigned above
2. Configure FastEthernet 0/1 with an IP address using the named general prefix
* config interface fastethernet0/1
* We can assign an ip using the named prefix so we do not need to re-type
   * e.g. "ipv6 address 2620:E4:C000::1/64"
   * This will give the interface the ip v6 address 2620:e4:c000:0:0:0:0:1 or 2620:e4:c000::1
3. Enable IPv6 local routing
* Cisco will not route IPv6 between directly connected interfaces by default - like it does with IPv4
* use command "ipv6 unicast-routing" from global config mode
4. Make sure FastEthernet 0/1 is not shutdown

## Commands ran: 
```
enable
conf t
ipv6 unicast-routing
ipv6 general-prefix champ-pre 2620:E4:C000::/64
interface fastethernet0/1
ipv6 address champ-pre ::1/64
no shutdown
exit
```
<img width="451" height="158" alt="image" src="https://github.com/user-attachments/assets/468f355a-880e-4db7-bdcb-e92ef1a8ca4f" />

*** 
<img width="297" height="138" alt="image" src="https://github.com/user-attachments/assets/96f2848f-3f6c-428f-8c25-f202d48c55f7" />


***

# Step II: config Champlain Host using SLAAC
1. SLAAC is a service that host can use to auto-assign an IP address based on the local routers prefix and the hosts MAC address
2. On Champlain Host- Desktop-IP configuration: Click Auto-Config under IPv6 Configration
3. You should see the IP address populate starting with 2620:e4:c000......
4. From the Desktop Command Prompt: ping 2620:e4:c000::1 and it should succeed

### Commands Ran: 
1. On the Champlain Host PC, I went to IP Config on the desktop and changed IPv6 from static to automatic
2. This was supposed to enable a proper ping from pc to router but it didn't so I ran these commands on the router to fix it
```
enable
conf t
interface fastethernet0/1
no ipv6 address champ-pre ::1/64
ipv6 address 2620:E4:C000::1/64
end
```
<img width="344" height="111" alt="image" src="https://github.com/user-attachments/assets/ff96a267-a316-419b-9802-b5ace539c8a7" />

***
<img width="371" height="250" alt="image" src="https://github.com/user-attachments/assets/6ee2a50f-4f17-4f9f-b20e-3979b129b0cc" />

***
<img width="531" height="391" alt="image" src="https://github.com/user-attachments/assets/0c58b09e-f0c3-4cd1-bfc2-1a3d4d1b4a7e" />

***

# Step III: Repeat Steps I and II for Middlebury
1. Perform the same steps for Middlebury but make sure to update the IPv6 networks/prefixes for Middlebury

### Configuring the MC Router
```
enable
conf t
ipv6 unicast-routing
ipv6 general-prefix midd-pre 2001:1890:139D::/64
interface fastethernet0/1
ipv6 address 2001:1890:139D::1/64
no shutdown
end
```

***
<img width="435" height="219" alt="image" src="https://github.com/user-attachments/assets/db71a87a-2a6d-4af3-9798-4d9a248b49cb" />

***
### Check to make sure connection works
1. Run `show ipv6 interface brief` for confirmation

<img width="320" height="110" alt="image" src="https://github.com/user-attachments/assets/1aabccb4-a372-4e7a-9cf7-9af5bb0522a0" />

2. Ping the router from Middlebury Host
<img width="329" height="232" alt="image" src="https://github.com/user-attachments/assets/1b22a849-387f-4c63-8c31-e74ab82e248a" />

# Step IV: Configure VTEL Router
1. Enable ipv6 unicast-routing as you did with Champlain and Middlebury
2. Assign an IP address to F0/0 using the "eui" shortcut.  This essentially sets the prefix and then uses that MAC address for the host portion.  This is similar to auto-config but is used on the router itself
* e.g. On interface FastEthernet 0/0: ipv6 address x.x.x.x::/64 eui-64  where x's are the VTEL prefix
3. Make sure interface is not shutdown
4. Exit config mode and run "show ipv6 interface brief" to see that an IPv6 address is assigned

### Config:

```
enable
conf t
ipv6 unicast-routing
interface fastethernet0/0
ipv6 address 1800:2200:185::/64 eui-64
no shutdown
end
show ipv6 interface brief
```
<img width="448" height="176" alt="image" src="https://github.com/user-attachments/assets/bf46d722-b772-4dc7-bdf1-d272ddf054ca" />

<img width="302" height="100" alt="image" src="https://github.com/user-attachments/assets/34d954c0-f26f-498e-af60-e192cbc2338d" />

***

# Step V: Configure Middlebury and Champlain router ISP interfaces to get IPv6 addresses

1. On both routers, for FastEthernet 0/0, set the ipv6 address to autoconfigure:
* ipv6 address autoconfig
2. Make sure interfaces are not shutdown
3. Use show ipv6 interface brief to make sure they have addresses on the VTEL network
4. Ping among the router VTEL addresses to ensure connectivity

### Commands ran: 
1. (on CC-R)

```
enable
configure terminal
interface fastethernet0/0
ipv6 address autoconfig
no shutdown
end
show ipv6 interface brief
```
<img width="457" height="238" alt="image" src="https://github.com/user-attachments/assets/297439b5-555c-4018-9e57-1d93c1dfd6eb" />


2. (on MC-R)
```
enable
configure terminal
interface fastethernet0/0
ipv6 address autoconfig
no shutdown
end
show ipv6 interface brief
```
<img width="453" height="235" alt="image" src="https://github.com/user-attachments/assets/b45c4432-2ded-4e46-9c05-1bf539306fd2" />


### Troubleshooting:
* Since there was no 8000 address added we need to fix that: 
* On both routers, run these commands to fix: 

* On CC-R: 
```
configure terminal
interface fastethernet0/0
shutdown
no shutdown
end
```

```
configure terminal
interface fastethernet0/0
no ipv6 address autoconfig
ipv6 address 1800:2200:185::/64 eui-64
end

***
ping 

* On MC-R
```
enable
conf t
interface fastethernet0/0
no ipv6 address autoconfig
ipv6 address 1800:2200:185::/64 eui-64
end
```

* Ping Tests
```
ping 1800:2200:185:0:2D0:FFFF:FE07:BD01
ping 1800:2200:185:0:201:C7FF:FE71:8E01
```
<img width="491" height="148" alt="image" src="https://github.com/user-attachments/assets/12d5eeca-2cce-46a9-b15c-45bce8be09ff" />



# Step VI: Configure IPv6 RIP so that the Routes are Broadcast
1. On all 3 routers - and each interface using IPv6 - enable RIP with a process number.
* From interface config mode "ipv6 rip processx enable" in which x can be any number but "1" is common.
2. Exit config mode: run the show ipv6 route command and you should see all of the networks on each of the routers
3. You should now be able to ping Champlain Host to Middlebury Host!

***

### Commands: 
* On CC-R
```
conf t
interface fastethernet0/0
ipv6 rip process1 enable
interface fastethernet0/1
ipv6 rip process1 enable
end
```
<img width="392" height="296" alt="image" src="https://github.com/user-attachments/assets/9d6e52dd-e490-47e0-8042-e3f2f0bab130" />

***


* On MC-R
```
conf t
interface fastethernet0/0
ipv6 rip process1 enable
interface fastethernet0/1
ipv6 rip process1 enable
end
```
<img width="401" height="309" alt="image" src="https://github.com/user-attachments/assets/bfe06323-d62c-46dc-9f3d-443cf5ccadd7" />


* On VTELL
```
conf t
interface fastethernet0/0
ipv6 rip process1 enable
end
```
<img width="408" height="257" alt="image" src="https://github.com/user-attachments/assets/d0c77902-0207-4d19-89bb-8c27002d2507" />



# Submit:

### Screenshots of output from "show ipv6 route" command on all 3 routers

<img width="392" height="296" alt="image" src="https://github.com/user-attachments/assets/9d6e52dd-e490-47e0-8042-e3f2f0bab130" />

***
<img width="401" height="309" alt="image" src="https://github.com/user-attachments/assets/bfe06323-d62c-46dc-9f3d-443cf5ccadd7" />

***
<img width="408" height="257" alt="image" src="https://github.com/user-attachments/assets/d0c77902-0207-4d19-89bb-8c27002d2507" />


### Screenshot of successful ping using ipv6 address between Champlain and Middlebury hosts
<img width="398" height="212" alt="image" src="https://github.com/user-attachments/assets/5cc8b769-9f65-4233-9c9c-d0447c8b3b91" />


# Resources: 
* [IPv6 Configuration on Cisco Packet Tracer](https://ipcisco.com/lesson/ipv6-configuration-on-cisco-packet-tracer/)