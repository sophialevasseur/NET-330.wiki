## [Module 8](https://github.com/sophialevasseur/NET-330/wiki/Module-8)

# Configuring OSPF in Packet Tracer:
### In this individual lab, you will configure OSPF for a small enterprise with 4 routers.


| Network Name | Network Address | Subnet Mask | Default Gateway | Router acting as Gateway  |
| -- | -- | -- | -- | --  |
| Border-to-Data Center | 10.23.1.0 | 255.255.255.248 | 10.23.1.1 | Border  |
| East-Router2 to Data Center | 10.23.1.20 | 255.255.255.252 | 10.23.1.21 | East-Router |
| DataCenter-to WestRouter4 | 10.23.1.32 | 255.255.255.252 | 10.23.1.33 | Data Center-Router |
| East | 10.23.20.0 | 255.255.255.0 | 10.23.20.1 | East-Router |
| West | 10.23.40.0 | 255.255.255.0 | 10.23.40.1 | West-Router |


## 1. Use IP info above to configure the network (this means assigning IP addresses to the appropriate router interfaces)

```
NOTE/Tips: 
The router-to-router subnets only have two addresses (/30) 
- the "router acting as gateway" gets the first useable address 
- and the other router on that network gets the next (only other) useable address.  
```

### IP Connections
| Device | Connection | IP | Subnet | CIDR |
| - | - | - | - | - |
| Border to Data Center | gig 0/0 | 10.23.1.1 | 255.255.255.248 | /29 |
| Data Center to Border | - | - | - | - |
| Data Center to East | - | - | - | - |
| Data Center to West | - | - | - | - |
| - | - | - | - | - |
| - | - | - | - | - |
| - | - | - | - | - |
| - | - | - | - | - |
| - | - | - | - | - |
| - | - | - | - | - |




## 2. Add your name as part of the hostname on each router (e.g. hostname Adam-EastRouter2)

```
This is required to demonstrate it is your own PT file in the screenshots
```


## 3. Assign ip to the East and West PC's from the appropriate network

## 4. Configure OSPF on all the routers: 
```
Create OSPF instance (router ospf instance_number)  [1 is fine]
Tell it to advertise on Area 0 all its (the router you are on) directly connected networks 
#(config-router) network network_address wildcard_mask area 0
```

## 5. Goal is to have East PC Ping West PC 

 

## 6. Submit Screenshots:

Successful ping of East and West PC
Output of "sh ip route" on Data Center Router (this should show that all of the networks are in the table, with East and West acquired through OSPF)
Output of "sh ip route" on East Router
Output of "sh ip route" on West Router
 
