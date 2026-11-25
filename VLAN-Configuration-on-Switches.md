## [Main Doc](https://github.com/sophialevasseur/NET-330/wiki/FA2022%E2%80%90Final-Project-Part-1-Instructions)

# VLAN Configuration on Switches

## Edge Switches
❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️

### Main-West-Edge ☃️ 2960
```
enable
conf t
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

### Main-Central-Edge ☃️ 2960
```
enable
conf t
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

### Main-Datacenter-Edge ☃️ 2960
```
enable 
conf t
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

### Main-East-Edge ☃️ 2960
```
enable
conf t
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


## Core Switch
❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️

### Main-Core ☃️ 2960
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

## Multi-layer switches
❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️
* `switchport trunk encapsulation dot1q`
   * **DESCRIPTION OF COMMAND**

### Main-West-Distribution ☃️ 3560
```
enable
conf t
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
end
write memory
```

### Main-Central-Distribution ☃️ 3560
```
enable 
conf t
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
end
write memory
```

### Main-East-Distribution ☃️ 3560
```
enable 
conf t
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
end
no shutdown
```













