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
| Data Center to Border | gig 0/2 | 10.23.1.2 | 255.255.255.248 | /29 |
| Data Center to East Router | gig 0/0 | 10.23.1.22 | 255.255.255.252 | /30 |
| Data Center to West Router | gig 0/1 | 10.23.1.33 | 255.255.255.252 | /30 |
| East Router to Data Center | gig 0/0 | 10.23.1.21 | 255.255.255.252 | /30 | 
| East Router to East Switch | gig 0/1 | 10.23.20.1 | 255.255.255.0 | /24 | 
| West Router to Data Center | gig 0/0 | 10.23.1.34 | 255.255.255.252 | /30 | 
| West Router to West Switch | gig 0/1 | 10.23.40.1 | 255.255.255.0 | /24 | 


## 2. Add your name as part of the hostname on each router (e.g. hostname Adam-EastRouter2)

```
This is required to demonstrate it is your own PT file in the screenshots
```
<img width="397" height="196" alt="image" src="https://github.com/user-attachments/assets/929104c7-1692-405c-9e88-5be697fee7cf" />

## 3. Assign ip to the East and West PC's from the appropriate network

| Device | IP | Subnet | CIDR | Default Gateway |
| - | - | - | - | - | 
| East PC | 10.23.20.10 | 255.255.255.0 | /24 | 10.23.20.1 | 
| West PC | 10.23.40.10 | 255.255.255.0 | /24 | 10.23.40.1 |

<img width="349" height="196" alt="image" src="https://github.com/user-attachments/assets/7c353438-8f59-44d8-9063-49e5bbde9a36" />

***

<img width="340" height="197" alt="image" src="https://github.com/user-attachments/assets/a74c39dc-3325-43d9-a1db-c01dcc62bb69" />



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
 
