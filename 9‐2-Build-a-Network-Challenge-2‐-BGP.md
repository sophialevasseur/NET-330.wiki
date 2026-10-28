## [Module 9](https://github.com/sophialevasseur/NET-330/wiki/Module-9)

# Guidelines:
* To do this - some additional work needs to be done on BTV Router
   * Set default route 0.0.0.0 0.0.0.0 to 192.168.2.1 (ISP) 
   * Use "default-information originate" in OSPF config to send default route to other routers in the area
   * Use "redistribute ospf 1" in BGP config to advertise all of the Foster 202 Co routes
* OSPF for routing within Foster 202 Co
* BGP routing for ISPs, Partner, Customer and external Foster 202
   * Define router instance
      * router bgp AS_Number_for_Router
   * Identify peers 
      * (config-router) neighbor ip_of_peer remote-as as-number_of_peer
   * Advertise Networks within that AS
      * Example: (config-router) network 10.10.52.0 mask 255.255.255.0
      * 192.168.1.0/30 and 192.168.2.0/30 are in AS 1010
      * 192.168.3.0/30 and 192.168.4.0/30 are in AS 2054
* Other than the default route on BTV router, no static routes should be used

# Configuring Interfaces
## BTV-Router:
* This will be the new link to the Vermont Router:
```
enable
conf t
interface fa0/1
ip address 192.168.2.2 255.255.255.252
no shutdown
exit
```
<img width="481" height="250" alt="image" src="https://github.com/user-attachments/assets/47a30730-b5c6-46dd-a078-bfdf7d7e60f1" />

## Vermont-ISP:
```
enable
conf t
hostname Vermont-ISP
interface fa0/1
ip address 192.168.2.1 255.255.255.252
no shutdown
interface fa0/0
ip address 192.168.1.1 255.255.255.252
no shutdown
exit
```
<img width="616" height="299" alt="image" src="https://github.com/user-attachments/assets/df9ce851-dae7-4d6a-bd19-4a7c0323ff13" />

## Pacific-ISP
```
enable
conf t
hostname Pacific-ISP
interface fa0/0
ip address 192.168.1.2 255.255.255.252
no shutdown
interface fa0/1
ip address 192.168.3.1 255.255.255.252
no shutdown
interface se0/1/0
ip address 192.168.4.1 255.255.255.252
clock rate 64000
no shutdown
exit
```
<img width="615" height="411" alt="image" src="https://github.com/user-attachments/assets/50d9ae08-7fe9-48fb-9a20-5f8c1d2baffa" />

## Partner-Company
```
enable
conf t
hostname Partner-Company
interface fa0/0
ip address 192.168.3.2 255.255.255.252
no shutdown
interface fa0/1
ip address 10.15.6.1 255.255.255.0
no shutdown
exit
```
<img width="617" height="352" alt="image" src="https://github.com/user-attachments/assets/d163b257-b14f-4966-a941-136e49f42fea" />

## Customer-Company
```
enable
conf t
hostname Customer-Company
interface se0/1/0
ip address 192.168.4.2 255.255.255.252
no shutdown
interface fa0/0
ip address 10.200.24.1 255.255.255.0
no shutdown
exit
```
<img width="616" height="395" alt="image" src="https://github.com/user-attachments/assets/95ca6b16-ebcf-4f86-862f-b83f660b0f23" />

# Routing
## BTV-Router
```
enable
conf t
ip route 0.0.0.0 0.0.0.0 192.168.2.1
router ospf 1
default-information originate
exit
router bgp 3033
neighbor 192.168.2.1 remote-as 1010
redistribute ospf 1
exit
copy run start
```
<img width="476" height="178" alt="image" src="https://github.com/user-attachments/assets/7cf4224b-1796-4718-b7e4-cb3903d30718" />

## Vermont-ISP
```
enable
conf t
router bgp 1010
neighbor 192.168.2.2 remote-as 3033
neighbor 192.168.1.2 remote-as 2054
network 192.168.1.0 mask 255.255.255.252
network 192.168.2.0 mask 255.255.255.252
exit
```
<img width="494" height="163" alt="image" src="https://github.com/user-attachments/assets/722a04ac-0398-4d17-9b4c-ad857cbba5aa" />

## Pacific-ISP
```
enable
conf t
router bgp 2054
neighbor 192.168.1.1 remote-as 1010
neighbor 192.168.3.2 remote-as 34908
neighbor 192.168.4.2 remote-as 5132
network 192.168.3.0 mask 255.255.255.252
network 192.168.4.0 mask 255.255.255.252
exit
```
<img width="515" height="190" alt="image" src="https://github.com/user-attachments/assets/aad292af-3c51-40fa-bbb7-10d3d38dc477" />

## Parnter-Company
```
enable
conf t
router bgp 34908
neighbor 192.168.3.1 remote-as 2054
network 10.15.6.0 mask 255.255.255.0
exit
```
<img width="524" height="147" alt="image" src="https://github.com/user-attachments/assets/e0c0bfc8-eaf8-48d2-bc55-6fbd91cb4764" />

## Customer-Company
```
enable
conf t
router bgp 5132
neighbor 192.168.4.1 remote-as 2054
network 10.200.24.0 mask 255.255.255.0
exit
copy run start
```
<img width="550" height="137" alt="image" src="https://github.com/user-attachments/assets/49af545c-8ccd-42cd-8703-141855991732" />

# Submit: 
### Screenshot of "sh ip route" on Pacific ISP ✅ 
<img width="603" height="407" alt="image" src="https://github.com/user-attachments/assets/911aa8e6-93f5-40f5-8e8c-3db11fa0e688" />

### Screenshot of "sh ip route" on Vermont ISP ✅
<img width="582" height="452" alt="image" src="https://github.com/user-attachments/assets/e2378481-c7b0-4b6e-9a2f-9eba91f23e90" />

### Screenshot of "sh ip route" on BTV-Router ✅
<img width="595" height="451" alt="image" src="https://github.com/user-attachments/assets/89de9875-9ea1-47ee-b493-8221521cd247" />

### Screenshot of Customer PC pinging Data-Center Station ✅ 
<img width="460" height="336" alt="image" src="https://github.com/user-attachments/assets/67035d51-a42d-4587-a82d-74e1da9c2491" />


