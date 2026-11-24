## [Module 15](https://github.com/sophialevasseur/NET-330/wiki/Module-15)

# Task 1: Creating my Packet Tracer Network Layout:
<img width="671" height="521" alt="image" src="https://github.com/user-attachments/assets/17ccc46d-3f66-455a-9454-a5bf98a29a71" />


***

# 1: Connect Devices with Cables as required
| Device | Connection | Device |
| - | - | - | 
| ISP Router | gig0/0 <--> gig0/0 | Main Campus Border | 
| Main Campus Border | gig0/1 <--> fa0/1 | Main Core | 
| Main Core | fa0/2 <--> fa0/1 | Main West Distribution | 
| Main Core | fa0/3 <--> fa0/1 | Main Central Distribution | 
| Main Core | fa0/4 <--> fa0/1 | Main East Distribution | 
| Main West Distribution | fa0/2 <--> fa0/1 | Main West Edge | 
| Main Central Distribution | fa0/2 <--> fa0/1 | Main Central Edge | 
| Main Central Distribution | fa0/3 <--> fa0/1 | Main Data Center Edge | 
| Main East Distribution | fa0/2 <--> fa0/1 | Main East Edge | 
| PC Clinic West  | fa0 <--> fa0/2 | Main West Edge | 
| PC Counseling West | fa0 <--> fa0/14 | Main West Edge | 
| PC Clinic Central | fa0 <--> fa0/2 | Main Central Edge  | 
| PC Production Data Center | fa0 <--> fa0/2 | Main Data Center Edge | 
| PC Psych East | fa0 <--> fa0/14 | Main East Edge | 


# 2: Configure IP Addresses

## Edge Switches

### West Edge Switch ~ 2960 ~
```
enable
conf t 
hostname Main-West-Edge
vtp mode transparent
vlan 20
name Clinic
vlan 30
name Guest
vlan 40
name Building-Control
vlan 60
name Counseling
exit
interface range fa0/2 - 5
switchport mode access
switchport access vlan 20
interface range fa0/6 - 9
switchport mode access
switchport access vlan 30
interface range fa0/10 - 13
switchport mode access
switchport access vlan 40
interface range fa0/14 - 17
switchport mode access
switchport access vlan 60
interface fa0/1
description Uplink to Main-West-Distribution
switchport mode trunk
switchport trunk allowed vlan 20,30,40,60
end
write memory
```

***

### Central Edge Switch ~ 2960 ~
```
enable
conf t
hostname Main-Central-Edge
vtp mode transparent
vlan 20
name Clinic
vlan 30
name Guest
vlan 40
name Building-Control
exit
interface range fa0/2 - 5
switchport mode access
switchport access vlan 20
interface range fa0/6 - 9
switchport mode access
switchport access vlan 30
interface range fa0/10 - 13
switchport mode access
switchport access vlan 40
interface fa0/1
description Uplink to Main-Central-Distribution
switchport mode trunk
switchport trunk allowed vlan 20,30,40
end
write memory
```
***

### Data Center Edge Switch ~ 2960 ~
```
enable
conf t
hostname Main-DataCenter-Edge
vtp mode transparent
vlan 70
name Production
vlan 80
name Development
vlan 90
name Health-Records
exit
interface range fa0/2 - 5
switchport mode access
switchport access vlan 70
interface range fa0/6 - 9
switchport mode access
switchport access vlan 80
interface range fa0/10 - 13
switchport mode access
switchport access vlan 90
interface fa0/1
description Uplink to Main-Central-Distribution
switchport mode trunk
switchport trunk allowed vlan 70,80,90
end
write memory
```
***

### East Edge Switch ~ 2960 ~
```
enable
conf t
hostname Main-East-Edge
vtp mode transparent
vlan 20
name Clinic
vlan 30
name Guest
vlan 40
name Building-Control
vlan 50
name Psych
exit
interface range fa0/2 - 5
switchport mode access
switchport access vlan 20
interface range fa0/6 - 9
switchport mode access
switchport access vlan 30
interface range fa0/10 - 13
switchport mode access
switchport access vlan 40
interface range fa0/14 - 17
switchport mode access
switchport access vlan 50
interface fa0/1
description Uplink to Main-East-Dist
switchport mode trunk
switchport trunk allowed vlan 20,30,40,50
end
write memory
```

***



## Core Switches
### Main Core ~ 2960 ~



## Distribution Switches
### West Distribution Switch ~ 3560 ~

### Central Distribution Switch ~ 3560 ~

### East Distribution Switch ~ 3560 ~


## Border Router
### Main Border ~ 2911 ~



## ISP Routers
### ISP Router ~ 2911 ~










