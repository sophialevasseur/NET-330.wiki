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
<img width="467" height="507" alt="image" src="https://github.com/user-attachments/assets/88719627-49e9-4dc2-a6f0-2d598047e644" />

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
description uplink to Main-Central-Distribution
switchport mode trunk
switchport trunk allowed vlan 20,30,40
end
write memory
```
<img width="453" height="482" alt="image" src="https://github.com/user-attachments/assets/b01f27fb-ef36-4441-a241-05149d88962c" />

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
description uplink to Main-Central-Distribution
switchport mode trunk
switchport trunk allowed vlan 70,80,90
end
write memory
```
<img width="457" height="481" alt="image" src="https://github.com/user-attachments/assets/299cc80f-56a9-4beb-9daf-a3c90a4aba02" />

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
description uplink to Main-East-Distribution
switchport mode trunk
switchport trunk allowed vlan 20,30,40,50
end
write memory
```
<img width="458" height="479" alt="image" src="https://github.com/user-attachments/assets/4bb2616a-87d6-42aa-a82e-b6b9de0dc5bd" />

***



## Core Switches
### Main Core ~ 2960 ~
```
enable
conf t
hostname Main-Core
vtp mode transparent
vlan 10
name Backbone
vlan 20
name Clinic
vlan 30
name Guest
vlan 40
name Building-Control
exit
interface fa0/1
description to Main-Campus-Border g0/1 
switchport mode access
switchport access vlan 10
interface range fa0/2 - 4
description trunks to West/Central/East Distribution
switchport mode trunk
switchport trunk allowed vlan 10,20,30,40
end
write memory
```
<img width="465" height="508" alt="image" src="https://github.com/user-attachments/assets/69f554ea-6842-4242-8545-51afaa0c0a47" />

***

## Distribution Switches
### West Distribution Switch ~ 3560 ~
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
interface fa0/1
description to Main-Core
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 10,20,30,40
interface fa0/2
description to Main-West-Edge
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 20,30,40,60
interface vlan 10
ip address 172.16.10.3 255.255.255.0
ip ospf message-digest-key 1 md5 Ch@mpl@in
no shutdown
interface vlan 60
ip address 172.16.12.1 255.255.255.0
no shutdown
exit
router ospf 1
router-id 3.3.3.3
network 172.16.10.0 0.0.0.255 area 0
network 172.16.12.0 0.0.0.255 area 0
area 0 authentication message-digest
passive-interface vlan 60
end
write memory
```
<img width="414" height="291" alt="image" src="https://github.com/user-attachments/assets/f2766c96-078f-43da-adfa-27bd97058510" />

***
<img width="393" height="347" alt="image" src="https://github.com/user-attachments/assets/dad9c5c5-dfb6-4f6c-8c2f-e4579bf5acce" />

### Central Distribution Switch ~ 3560 ~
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
interface fa0/1
description to Main-Core
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 10,20,30,40
interface fa0/2
description to Main-Central-Edge
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 20,30,40
interface fa0/3
description to Main-DataCenter-Edge
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 70,80,90
interface vlan 10
ip address 172.16.10.2 255.255.255.0
ip ospf message-digest-key 1 md5 Ch@mpl@in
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
exit
router ospf 1
router-id 2.2.2.2
network 172.16.0.0 0.0.255.255 area 0
area 0 authentication message-digest
passive-interface vlan 20
passive-interface vlan 30
passive-interface vlan 40
passive-interface vlan 70
passive-interface vlan 80
passive-interface vlan 90
end
write memory
```
<img width="427" height="482" alt="image" src="https://github.com/user-attachments/assets/6f2c02b0-107c-4f39-87fa-d74cc28632e9" />

*** 
<img width="440" height="481" alt="image" src="https://github.com/user-attachments/assets/82be04e2-0a5b-4f9b-97e0-7ba28a2e7c01" />

***
<img width="497" height="279" alt="image" src="https://github.com/user-attachments/assets/0b3a0e61-7b2d-4d58-a20d-0dc8f1f5579e" />

***

### East Distribution Switch ~ 3560 ~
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
exit
interface fa0/1
description to Main-Core
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 10,20,30,40
interface fa0/2
description to Main-East-Edge
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 20,30,40,50
interface vlan 10
ip address 172.16.10.4 255.255.255.0
ip ospf message-digest-key 1 md5 Ch@mpl@in
no shutdown
interface vlan 50
ip address 172.16.11.1 255.255.255.0
no shutdown
exit
router ospf 1
router-id 4.4.4.4
network 172.16.10.0 0.0.0.255 area 0
network 172.16.11.0 0.0.0.255 area 0
area 0 authentication message-digest
passive-interface vlan 50
end
write memory
```
<img width="418" height="434" alt="image" src="https://github.com/user-attachments/assets/2ec654f6-5c8f-4366-a693-9ae0bb02a579" />

***
<img width="485" height="221" alt="image" src="https://github.com/user-attachments/assets/4edac1de-88e1-4af0-b812-f82a473d955a" />

***

## Border Router
### Main Border ~ 2911 ~
```
enable
conf t
hostname Main-Campus-Border
interface g0/0
description to ISP 
ip address 152.16.10.2 255.255.255.252
ip nat outside
no shutdown
interface g0/1
description To Main-Core 
ip address 172.16.10.1 255.255.255.0
ip ospf message-digest-key 1 md5 Hosp1tal
ip nat inside
no shutdown
exit
ip route 0.0.0.0 0.0.0.0 152.16.10.1
access-list 1 permit 172.16.0.0 0.0.255.255
ip nat inside source list 1 interface g0/0 overload
router ospf 1
router-id 1.1.1.1
network 172.16.10.0 0.0.0.255 area 0
area 0 authentication message-digest
default-information originate
end
write memory
```
<img width="505" height="479" alt="image" src="https://github.com/user-attachments/assets/9513aba2-71a9-47db-b5d1-a62d04f3410d" />

***

## ISP Routers
### ISP Router ~ 2911 ~
```
enable
conf t
hostname ISP-Router
interface g0/0
description To Hospital Main-Campus-Border
ip address 152.16.10.1 255.255.255.252
no shutdown
interface loopback 0
description Simulated Internet host
ip address 8.8.8.8 255.255.255.255
end
write memory
```
<img width="461" height="380" alt="image" src="https://github.com/user-attachments/assets/63ffe281-a86b-4d28-8671-98c2f2d7c219" />


# Submission: 
### 3560 Switch Verification
<img width="527" height="490" alt="image" src="https://github.com/user-attachments/assets/b51b5e47-a69a-455d-a943-8624d5e1958a" />

### 2960 Switch Verification
<img width="421" height="284" alt="image" src="https://github.com/user-attachments/assets/6793f4c2-437d-42f2-b685-3caa608c9d78" />

### PC Ping Verification




