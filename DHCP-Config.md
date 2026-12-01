## [Main Doc](https://github.com/sophialevasseur/NET-330/wiki/FA2022%E2%80%90Final-Project-Part-2)

# North Edge and Distribution Set up: 
## North Edge: 
* Since I have not yet touched the 
```
enable
configure terminal
hostname North-Edge
vtp mode transparent
vlan 210
name N-Clinic
vlan 220
name N-Guest
vlan 230
name N-Building-Control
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
description Uplink to North-Distribution
switchport mode trunk
switchport trunk allowed vlan 210,220,230
end
write memory
```

## North Distribution: 
```
enable
configure terminal
hostname North-Distribution
ip routing
vtp mode transparent
vlan 210
name N-Clinic
vlan 220
name N-Guest
vlan 230
name N-Building-Control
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



