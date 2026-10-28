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

# Submit: 
### Screenshot of "sh ip route" on Pacific ISP ❌ 
### Screenshot of "sh ip route" on Vermont ISP ❌
### Screenshot of "sh ip route" on BTV-Router ❌
### Screenshot of Customer PC pinging Data-Center Station ❌


