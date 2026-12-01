## [Main Doc](https://github.com/sophialevasseur/NET-330/wiki/FA2022%E2%80%90Final-Project-Part-1-Instructions)
 
# IP Configurations 

## Routers
❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️
* For the routers make sure to configure...
   * IP addresses on interfaces

* `description to location`
   * This command creates a label that will help you identify the connection later.

* `interface loopback #`
   * This command creates or enters configuration mode for virtual loopback interface # (whatever number that may be).

### ISP-Router ☃️ 2911
* Router IP Address: 
   * 152.16.10.1 

```
enable
conf t
hostname ISP-Router
interface g0/0
description to Main-Campus-Border
ip address 152.16.10.1 255.255.255.252
no shutdown
interface loopback 0
description Simulated Internet host
ip address 8.8.8.8 255.255.255.255
end
write memory
```
<img width="461" height="380" alt="image" src="https://github.com/user-attachments/assets/63ffe281-a86b-4d28-8671-98c2f2d7c219" />

***

### Main-Campus-Boarder ☃️ 2911
* Router IP Address
   * 152.16.10.2

```
enable
conf t
hostname Main-Campus-Border
interface g0/0
description to ISP  
ip address 152.16.10.2 255.255.255.252
no shutdown
interface g0/1
description To Main-Core 
ip address 172.16.10.1 255.255.255.0
no shutdown
write memory
```

***

## Multi-Layer Switches
❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️\
* For multi-layer switches 
   * Define the VLANS
   * Set IP addresses on the VLAN interfaces

* `ip routing`
   * Turns on layer 3 routing on multi-layer switches
   * VLAN interfaces can't route between devices without ip routing configured
* `vtp mode transparent`
   * Sets the switch to trunk mode

### West Distribution Switch ☃️ 3560 
```
enable
conf t
hostname Main-West-Distribution
ip routing
vtp mode transparent
vlan 10
name Backbone
vlan 20
name Clinic
vlan 30
name Guest
vlan 40
name Building-Control
vlan 60
name Counseling
exit
interface vlan 10
ip address 172.16.10.3 255.255.255.0
no shutdown
interface vlan 60
ip address 172.16.12.1 255.255.255.0
no shutdown
write memory
```

*** 

### Central Distribution Switch ☃️ 3560 
```
enable
conf t
hostname Main-Central-Distribution
ip routing
vtp mode transparent
vlan 10
name Backbone
vlan 20
name Clinic
vlan 30
name Guest
vlan 40
name Building-Control
vlan 70
name Production
vlan 80
name Development
vlan 90
name Health-Records
exit
interface vlan 10
ip address 172.16.10.2 255.255.255.0
no shutdown
interface vlan 20
ip address 172.16.0.1 255.255.252.0
no shutdown
interface vlan 30
ip address 172.16.4.1 255.255.252.0
no shutdown
interface vlan 40
ip address 172.16.8.1 255.255.254.0
no shutdown
interface vlan 70
ip address 172.16.13.1 255.255.255.0
no shutdown
interface vlan 80
ip address 172.16.14.1 255.255.255.0
no shutdown
interface vlan 90
ip address 172.16.15.1 255.255.255.0
no shutdown
write memory
```

***

### East Distribution Switch ☃️ 3560 
```
enable
conf t
hostname Main-East-Distribution
ip routing
vtp mode transparent
vlan 10
name Backbone
vlan 20
name Clinic
vlan 30
name Guest
vlan 40
name Building-Control
vlan 50
name Psych
no shutdown
interface vlan 10
ip address 172.16.10.4 255.255.255.0
no shutdown
interface vlan 50
ip address 172.16.11.1 255.255.255.0
no shutdown
write memory
```









