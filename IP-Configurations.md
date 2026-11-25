## [Main Doc](https://github.com/sophialevasseur/NET-330/wiki/FA2022%E2%80%90Final-Project-Part-1-Instructions)

# IP Configurations 

## Routers
### ISP-Router ❄️ 2911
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

### Main-Campus-Boarder ❄️ 2911
```
hostname Main-Campus-Border
interface g0/0
description to ISP  
ip address 152.16.10.2 255.255.255.252
no shutdown
interface g0/1
description To Main-Core 
ip address 172.16.10.1 255.255.255.0
no shutdown
```

***

## Multi-Layer Switches

### West Distribution Switch ❄️ 3560 


### Central Distribution Switch ❄️ 3560 


### East Distribution Switch ❄️ 3560 












