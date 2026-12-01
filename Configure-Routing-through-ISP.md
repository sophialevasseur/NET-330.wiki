## [Main Doc](https://github.com/sophialevasseur/NET-330/wiki/FA2022%E2%80%90Final-Project-Part-2)

# Cabling: 
* Connect ISP-Router G0/1 to North Distribution G0/1
* Connect ISP-Router G0/2 to South Distribution G0/1



# Add North and South to ISP: 
* We will be changing the ISP link to a /24 and adding North and South:
### ISP Router:
```
enable
conf t
interface g0/0
ip address 152.16.10.1 255.255.255.0
interface g0/1
description to North-Distribution
ip address 89.25.202.1 255.255.255.0
no shutdown
interface g0/2
description to South-Distribution
ip address 212.232.16.1 255.255.255.0
no shutdown
end
write memory
```

### Main Campus Border
```
enable
configure terminal
interface g0/0
 ip address 152.16.10.2 255.255.255.0
exit
ip route 0.0.0.0 0.0.0.0 152.16.10.1
end
write memory
```

### North Distribution
```

```

### South Distribution
```

```







