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
<img width="463" height="324" alt="image" src="https://github.com/user-attachments/assets/4ee5f462-f064-49c5-a010-b99e1412327a" />

### Main Campus Border
```
enable
conf t
interface g0/0
ip address 152.16.10.2 255.255.255.0
exit
ip route 0.0.0.0 0.0.0.0 152.16.10.1
end
write memory
```
<img width="350" height="171" alt="image" src="https://github.com/user-attachments/assets/d34da4ac-12ab-4006-adbf-58a68f9643e8" />

### North Distribution
```
enable
conf t
interface vlan 1
description public link to ISP
ip address 89.25.202.2 255.255.255.0
no shutdown
exit
ip route 0.0.0.0 0.0.0.0 89.25.202.1
end
write memory
```
<img width="397" height="225" alt="image" src="https://github.com/user-attachments/assets/02372ff7-ced5-4006-9320-7be0187270d7" />

### South Distribution
```
enable
conf t
interface vlan 1
description public link to ISP
ip address 212.232.16.2 255.255.255.0
no shutdown
exit
ip route 0.0.0.0 0.0.0.0 212.232.16.1
end
write memory
```
<img width="401" height="224" alt="image" src="https://github.com/user-attachments/assets/cdadda19-9c29-4f2f-9adb-d17f1d240d01" />




