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





***

# Step II: config Champlain Host using SLAAC
1. SLAAC is a service that host can use to auto-assign an IP address based on the local routers prefix and the hosts MAC address
2. On Champlain Host- Desktop-IP configuration: Click Auto-Config under IPv6 Configration
3. You should see the IP address populate starting with 2620:e4:c000......
4. From the Desktop Command Prompt: ping 2620:e4:c000::1 and it should succeed

***

# Step III: Repeat Steps I and II for Middlebury
1. Perform the same steps for Middlebury but make sure to update the IPv6 networks/prefixes for Middlebury

***

# Step IV: Configure VTEL Router
1. Enable ipv6 unicast-routing as you did with Champlain and Middlebury
2. Assign an IP address to F0/0 using the "eui" shortcut.  This essentially sets the prefix and then uses that MAC address for the host portion.  This is similar to auto-config but is used on the router itself
* e.g. On interface FastEthernet 0/0: ipv6 address x.x.x.x::/64 eui-64  where x's are the VTEL prefix
3. Make sure interface is not shutdown
4. Exit config mode and run "show ipv6 interface brief" to see that an IPv6 address is assigned

***

# Step V: Configure Middlebury and Champlain router ISP interfaces to get IPv6 addresses

1. On both routers, for FastEthernet 0/0, set the ipv6 address to autoconfigure:
* ipv6 address autoconfig
2. Make sure interfaces are not shutdown
3. Use show ipv6 interface brief to make sure they have addresses on the VTEL network
4. Ping among the router VTEL addresses to ensure connectivity

***

# Step VI: Configure IPv6 RIP so that the Routes are Broadcast
1. On all 3 routers - and each interface using IPv6 - enable RIP with a process number.
* From interface config mode "ipv6 rip processx enable" in which x can be any number but "1" is common.
2. Exit config mode: run the show ipv6 route command and you should see all of the networks on each of the routers
3. You should now be able to ping Champlain Host to Middlebury Host!

***
# Submit:

### Screenshots of output from "show ipv6 route" command on all 3 routers

### Screenshot of successful ping using ipv6 address between Champlain and Middlebury hosts


# Resources: 
* [IPv6 Configuration on Cisco Packet Tracer](https://ipcisco.com/lesson/ipv6-configuration-on-cisco-packet-tracer/)