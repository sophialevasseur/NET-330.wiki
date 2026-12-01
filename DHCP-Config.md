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
### 2. On the server navigate to Services > DHCP > On
<img width="515" height="205" alt="image" src="https://github.com/user-attachments/assets/9bb553ef-69cc-4998-9a96-d2b02d764011" />

### 3. Add VLANs to the server pool with backbone set as the default serverpool
<img width="518" height="509" alt="image" src="https://github.com/user-attachments/assets/4aad237f-1526-484b-a63e-5843eee12c97" />

### 4. Add the helper addresses on the Distribution Switches
**Main Central Distribution Switch**:

```
enable 
conf t
interface vlan 20
ip helper-address 172.16.13.2
interface vlan 30
ip helper-address 172.16.13.2
interface vlan 40
ip helper-address 172.16.13.2
interface vlan 80
ip helper-address 172.16.13.2
interface vlan 90
ip helper-address 172.16.13.2
end
write memory
```
<img width="359" height="212" alt="image" src="https://github.com/user-attachments/assets/3553916b-e64b-4e21-942b-4a551fb5414b" />

***

**Main West Distribution Switch**:

```
enable
conf t
interface vlan 60
ip helper-address 172.16.13.2
end
write memory
```
<img width="360" height="163" alt="image" src="https://github.com/user-attachments/assets/045a8dfd-1f92-4340-93b2-e95dadb138f2" />

**Main East Distribution Switch**:

```
enable
conf t
interface vlan 50
ip helper-address 172.16.13.2
end
write memory
```
<img width="361" height="146" alt="image" src="https://github.com/user-attachments/assets/bda0a5ec-51ed-4a69-8314-47e3d528e683" />

### 5. Switch the PCs on the Main hospital network to DHCP by opening Desktop > IP Configuration > DHCP
<img width="307" height="182" alt="image" src="https://github.com/user-attachments/assets/012afaa5-9828-4cad-978a-bf8f972d0ad6" />

# North and South DHCP: 
### 1. Add a server to North-Edge named North DHCP Server, and give it proper IP address, subnet mask, and gateway address. (REPEAT FOR SOUTH)
<img width="335" height="192" alt="image" src="https://github.com/user-attachments/assets/41c8fd75-b527-4785-b77b-8a6acc7945cc" />

### 2. Starting on North server go to Services > DHCP > On. (REPEAT FOR SOUTH)
<img width="401" height="146" alt="image" src="https://github.com/user-attachments/assets/37d6ec63-58df-43a6-ac2b-4febfb98fd46" />

*** 
<img width="430" height="164" alt="image" src="https://github.com/user-attachments/assets/7be551a9-9fd3-4184-a0b7-5d7477ece56d" />

***

### 3. Create a server pool for Clinic and Guest (REPEAT FOR SOUTH):
<img width="526" height="329" alt="image" src="https://github.com/user-attachments/assets/64d322cf-6448-4c6c-a0a1-9706e809644f" />

***
<img width="529" height="339" alt="image" src="https://github.com/user-attachments/assets/5e68a9a2-4817-43a9-9940-3716255b7df1" />

***

### 4. Add helper addresses to North and South distribution: 
* **North**
```
enable
conf t
interface vlan 220
ip helper-address 172.16.19.2
end
write memory
```
<img width="320" height="131" alt="image" src="https://github.com/user-attachments/assets/16a523e8-1655-4853-a704-2421d06abcdd" />

***

* **South**
```
enable
conf t
interface vlan 120
ip helper-address 172.16.16.2
end
write memory
```
<img width="347" height="138" alt="image" src="https://github.com/user-attachments/assets/7de2e878-6f48-4228-9bc4-e03c79a0a95f" />

***


# Check: 
### Counseling West can still ping psych east 
<img width="339" height="228" alt="image" src="https://github.com/user-attachments/assets/0afd3cef-7fa3-4dd8-9b56-a2347cbe63fd" />





