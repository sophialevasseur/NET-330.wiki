## [Main Doc](https://github.com/sophialevasseur/NET-330/wiki/FA2022%E2%80%90Final-Project-Part-1-Instructions)

# Configure OSPF with Authentication

## Router Config
❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️

* On the routers, make sure to...
   * Configure OSPF on the Main Campus routers
   * Use OSPF authentication
   * Assign IP addresses from the VLAN to those workstations
   * Confirm OSPF is working by pinging between VLANs

### Main-Campus-Border ☃️ 
```
enable
conf t
interface g0/1
ip ospf message-digest-key 1 md5 Ch@mpl@in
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

### Main-West-Distribution ☃️
```
enable
conf t
interface vlan 10
ip ospf message-digest-key 1 md5 Ch@mpl@in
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

### Main-Central-Distribution ☃️
```
enable
conf t
interface vlan 10
ip ospf message-digest-key 1 md5 Ch@mpl@in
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

### Main-East-Distribution ☃️
```
enable 
conf t
interface vlan 10
ip ospf message-digest-key 1 md5 Ch@mpl@in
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









