## [Main Doc](https://github.com/sophialevasseur/NET-330/wiki/FA2022%E2%80%90Final-Project-Part-2)

# North/South Edge and Distribution Set up: 
* Since I have not yet touched the North or South campuses. I need to configure vlans and ports.

## North Edge: 
```
enable
conf t
hostname North-Edge
vtp mode transparent
vlan 210
name North-Clinic
vlan 220
name North-Guest
vlan 230
name North-Building-Control
exit
interface range fa0/2 - 5
switchport mode access
switchport access vlan 210
interface range fa0/6 - 9
switchport mode access
switchport access vlan 220
interface range fa0/10 - 13
switchport mode access
switchport access vlan 230
interface fa0/1
description uplink to North-Distribution
switchport mode trunk
switchport trunk allowed vlan 210,220,230
end
write memory
```
<img width="449" height="362" alt="image" src="https://github.com/user-attachments/assets/854668d6-bc88-4869-9f7c-419057e13aa0" />

## North Distribution: 
```
enable
conf t
hostname North-Distribution
ip routing
vtp mode transparent
vlan 210
name North-Clinic
vlan 220
name North-Guest
vlan 230
name North-Building-Control
exit
interface fa0/1
description To North-Edge
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 210,220,230
interface vlan 210
ip address 172.16.19.1 255.255.255.0
no shutdown
interface vlan 220
ip address 172.16.20.1 255.255.255.0
no shutdown
interface vlan 230
ip address 172.16.21.1 255.255.255.0
no shutdown
end
write memory
```
<img width="431" height="479" alt="image" src="https://github.com/user-attachments/assets/daa5f321-481a-48f5-bc15-78f7b3c7c9ce" />

# South Edge and Distribution Set up: 
## South Edge: 
```
enable
conf t
hostname South-Edge
vtp mode transparent
vlan 110
name South-Clinic
vlan 120
name South-Guest
vlan 130
name South-Building-Control
exit
interface range fa0/2 - 5
switchport mode access
switchport access vlan 110
interface range fa0/6 - 9
switchport mode access
switchport access vlan 120
interface range fa0/10 - 13
switchport mode access
switchport access vlan 130
interface fa0/1
description uplink to South-Distribution
switchport mode trunk
switchport trunk allowed vlan 110,120,130
end
write memory
```
<img width="457" height="368" alt="image" src="https://github.com/user-attachments/assets/73012121-d997-4246-8d72-67ba9fe24fa5" />


## South Distribution: 
```
enable
configure terminal
hostname South-Distribution
ip routing
vtp mode transparent
vlan 110
name South-Clinic
vlan 120
name South-Guest
vlan 130
name South-Building-Control
exit
interface fa0/1
description To South-Edge
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 110,120,130
interface vlan 110
ip address 172.16.16.1 255.255.255.0
no shutdown
interface vlan 120
ip address 172.16.17.1 255.255.255.0
no shutdown
interface vlan 130
ip address 172.16.18.1 255.255.255.0
no shutdown
end
write memory
```
<img width="403" height="426" alt="image" src="https://github.com/user-attachments/assets/a9db8289-30cc-4df7-ac6d-dc1dc5d7fbe3" />

# Main DHCP Server: 
### 1. On the main data center edge place a new server named Main DHCP Server. Configure server with correct IP and Gateway Address.
<img width="189" height="269" alt="image" src="https://github.com/user-attachments/assets/1eacca84-e2ad-4328-a878-a2b65cb5228b" />

***
### 2. On the server...









