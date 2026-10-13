## [Module 6](https://github.com/sophialevasseur/NET-330/wiki/Module-6)

# NAT Configuration - PAT (Port Address Translation):

1. In Dynamic Nat, translations are made IP to IP. So you need as many global IP address as you have inside local address. That's an issue if you have few global IP address and hundreds of inside local address to translate. In such situations, you need to use PAT.

2. For this lab,  we are going to configure the topology below so that the private address PC's (on the 192.168.0.0/24 network) will all use 30.0.0.120 as their (shared) Public IP address

## Lab Topology
* Use [NAT-PAT-Lab-2.pkt](https://champlain.instructure.com/courses/2682564/files/407188785?wrap=1)[Download NAT-PAT-Lab-2.pkt](https://champlain.instructure.com/courses/2682564/files/407188785/download?download_frd=1) as starter file.

* In this example our internal network is using the 192.168.0.0 network and we have one public ip addresses to use- 30.0.0.120.

   * Router1  is going to be the NAT device

<img width="499" height="301" alt="image" src="https://github.com/user-attachments/assets/455dec3c-44c3-4091-be39-ffc90a574d54" />

# Configure Router Interfaces

## On Router 1: 
* With the constraints: FE 0/0 192.168.0.1/24 and Serial 0/0/0 30.0.0.1/8

   * R1>`enable`
   * R1#`conf t`
   * R1(config)#`interface fa0/0`
   * R1(config-if)#`ip address 192.168.0.1 255.255.255.0`
   * R1(config-if)#`ip nat inside`
   * R1(config-if)#`no shutdown`
   * R1(config)#`interface serial 0/0/0`
   * R1(config-if)#`ip address 30.0.0.1 255.0.0.0`
   * R1(config-if)#`ip nat outside`
   * R1(config-if)#`no shutdown`
<img width="613" height="351" alt="image" src="https://github.com/user-attachments/assets/8348ec37-8131-42d0-b97a-187421da4e3b" />


## On Router 2: 
* With the constraints: FE 0/0 20.0.0.1/8 and Serial 0/0/0 30.0.0.2/8

   * R2>`enable`
   * R2#`conf t`
   * R2(config)#`interface fa0/0`
   * R2(config-if)#`ip address 20.0.0.1 255.0.0.0`
   * R2(config-if)#`no shutdown`
   * R2(config)#`interface serial 0/0/0`
   * R2(config-if)#`ip address 30.0.0.2 255.0.0.0`
   * R2(config-if)#`no shutdown`
<img width="606" height="306" alt="image" src="https://github.com/user-attachments/assets/8ee12981-30ae-4f16-9caa-6ab6f37462e8" />


# Configure Routing

## On Router 1: 
* Set the Default Route (or Gateway of Last Resort) to Router 2

   * R1(config)#`ip route 0.0.0.0 0.0.0.0 30.0.0.2`
<img width="348" height="103" alt="image" src="https://github.com/user-attachments/assets/8a5bc9f3-e489-4bb3-b307-ed8a575db5c8" />


* At this point, there should be no connectivity between the PC's and the external networks/server. Ping will fail to 20.0.0.2
<img width="429" height="225" alt="image" src="https://github.com/user-attachments/assets/0d048c29-d81a-4f0c-8432-bf4bdf66b1c4" />

## Configure PAT on Router 1

1. Define "Inside" and "Outside" interfaces

   * R1(config)#`interface fa0/0`
   * R1(config-if)#`ip nat inside`
   * R1(config)#`interface serial 0/0/0`
   * R1(config-if)#`ip nat outside`
<img width="287" height="116" alt="image" src="https://github.com/user-attachments/assets/924c7b8c-3eb9-4279-a853-781510d1677d" />


2. Create Address Pool named "test" for the Public IP addresses that 192.168 clients can use. It only has 1 IP in the pool (30.0.0.120)
   * R1(config)#`ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0`
<img width="548" height="88" alt="image" src="https://github.com/user-attachments/assets/2756dc69-3570-4d33-bf54-ab7ef77b9df9" />

3. Create an access-list that defines which internal IP's can use the Public IP pool test
   * R1(config)#`access-list 1 permit 192.168.0.0 0.0.0.255`
<img width="419" height="79" alt="image" src="https://github.com/user-attachments/assets/8f80129c-6360-44f3-9e38-c80e518870fe" />


4. Assign pool and access rule to interface with nat statement - basically saying that access-list 1 (192.168 addresses) can be translated to the PAT IP' from pool "test" when going from the "inside" to "outside". Overload states that the IP can be used by many (up to 64,000) clients.

   * R1(config)#`ip nat inside source list 1 pool test overload`
<img width="463" height="96" alt="image" src="https://github.com/user-attachments/assets/34599cad-c051-48e3-a612-1c7921236057" />

5. Verification:
   * R1#`show ip nat translations`
<img width="565" height="140" alt="image" src="https://github.com/user-attachments/assets/ca9d5ef8-c115-42b2-bb3a-eaa1ffac80d3" />


