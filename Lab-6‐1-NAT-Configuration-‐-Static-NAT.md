## [Module 6](https://github.com/sophialevasseur/NET-330/wiki/Module-6)

# Class Activity 1 - Configuring Static NAT

1. Configuring of static NAT is straight forward. In this example, we have a web server connected to Router 1. Our web server is using the Private IP address of 10.0.0.2.

2. Our goal is to "masquerade" the source IP so we want to use  a static "mapping" of 50.0.0.1 as the public IP address for this server.

3. Our task is to configure NAT on Router 1 to translate  to the web server's local IP of 10.0.0.2  to a public address of  50.0.0.1.

* **Network Diagram**: We want 10.0.0.2 to be accessible as 50.0.0.1 from 30.0.0.2 
<img width="475" height="290" alt="image" src="https://github.com/user-attachments/assets/9242371b-3351-4b97-9d2c-de7ea82428bf" />



# Configuration of Router Interfaces:

## Configure interfaces on Router 1 (R1):

   * Router>`enable`
   * Router#`configure terminal`
   * Router(config)#`hostname R1`
   * R1(config)#`interface fastethernet 0/0`
   * R1(config-if)#`ip address 10.0.0.1 255.0.0.0`
   * R1(config-if)#`no shutdown`
   * R1(config-if)#`exit`
   * R1(config)#`interface serial 0/0/0`
   * R1(config-if)#`ip address 20.0.0.2 255.0.0.0`
   * R1(config-if)#`no shutdown`
   * R1(config-if)#`exit`
<img width="458" height="256" alt="image" src="https://github.com/user-attachments/assets/4eac9b2a-9a17-47bc-a175-5a5144a54927" />


## Configure Interfaces on Router 0 (R0)

   * Router>`enable`
   * Router#`configure terminal`
   * Router(config)#`hostname R0`
   * R0(config)#`interface fastethernet 0/0`
   * R0(config-if)#`ip address 30.0.0.1 255.0.0.0`
   * R0(config-if)#`no shutdown`
   * R0(config-if)#`exit`
   * R0(config)#`interface serial 0/0/0`
   * R0(config-if)#`ip address 20.0.0.1 255.0.0.0`
   * R0(config-if)#`clock rate 64000`
   * R0(config-if)#`bandwidth 64`
   * R0(config-if)#`no shutdown`
   * R0(config-if)#`exit`
<img width="467" height="270" alt="image" src="https://github.com/user-attachments/assets/e850c803-e074-4a4a-a8d2-ee4795eb066c" />

# Configure Routing:

## On Router 1:

   * R1(config)#`ip route 30.0.0.0 255.0.0.0 20.0.0.1`
<img width="258" height="50" alt="image" src="https://github.com/user-attachments/assets/2cc1b352-c032-4b31-9654-6bb8516c444c" />


## On Router 0:

   * R0(config)#`ip route 50.0.0.0 255.0.0.0 20.0.0.2`
<img width="259" height="52" alt="image" src="https://github.com/user-attachments/assets/93168cfb-0505-479e-8a7a-741dc9dd8394" />

* From the PC's, test connectivity by pinging the router address of 20.0.0.1 and 30.0.0.1

* As you have seen in the configuration, there is no direct route to 10.0.0.2 from the  30.0.0.0/8 network. So the PCs cannot reach it - test with ping and it should fail.
<img width="320" height="472" alt="image" src="https://github.com/user-attachments/assets/be524444-e1da-4b45-ada3-88636ec30a0d" />


# Configure Static NAT on Router 1

## 1. Define "Inside" and "Outside" on your NAT interfaces:

   * R1(config)#`interface fastEthernet 0/0`
   * R1(config-if)#`ip nat inside`
   * R1(config-if)#`exit`
   * R1(config)#`interface serial 0/0/0`
   * R1(config-if)#`ip nat outside`
   * R1(config-if)#`exit`
<img width="236" height="92" alt="image" src="https://github.com/user-attachments/assets/efdba61d-6d30-4986-9dcd-7e4eb64437f0" />

## 2. Create the Static Rule:
   * R1(config)#`ip nat inside source static 10.0.0.2 50.0.0.1`
<img width="313" height="56" alt="image" src="https://github.com/user-attachments/assets/092713ea-4f98-4c9d-b884-efed6eb532b6" />

* You should now be able to ping the web server using it's NAT address of 50.0.0.1
* Open up the web page of 50.0.0.1 on one of the PC's
* Submit Screenshot of the PC successfully viewing the page at 50.0.0.1
<img width="524" height="197" alt="image" src="https://github.com/user-attachments/assets/b9b8c5db-8129-4eb1-9617-c90813697508" />






