## [Main Doc](https://github.com/sophialevasseur/NET-330/wiki/FA2022%E2%80%90Final-Project-Part-2)

### Main Border: 
```
enable
conf t
access-list 1 permit 172.16.0.0 0.0.255.255
ip nat inside source list 1 interface g0/0 overload
end
write memory
```

***

### North Distribution
```
enable
conf t
interface vlan 210
ip nat inside
interface vlan 220
ip nat inside
interface vlan 230
ip nat inside
interface vlan 1
ip nat outside
no shutdown
exit
access-list 1 permit 172.16.0.0 0.0.255.255
ip nat inside source list 1 interface vlan 1 overload
end
write memory
```

***

### South Distribution
```
enable
conf t
interface vlan 110
ip nat inside
interface vlan 120
ip nat inside
interface vlan 130
ip nat inside
interface vlan 1
ip nat outside
no shutdown
exit
access-list 1 permit 172.16.0.0 0.0.255.255
ip nat inside source list 1 interface vlan 1 overload
end
write memory
```