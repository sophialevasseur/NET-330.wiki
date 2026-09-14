## [Module 3](https://github.com/sophialevasseur/NET-330/wiki/Module-3)

# Lab Set-Up
* In order to demonstrate and inspect the DHCP process, you will perform some captures of DHCP communications. 
* Use a computer that you have admin rights on - or 
* UPDATE for Live Kali in Foster 202:
   1. Plug USB into PC - make sure orange light is on
   2. Reboot and hit F8 at the ASUS Screen
   3. Select "VendorProductCode..." non UEFI
   4. Select Kali
   5. Select Live kali AMD64

# Instructions 
1. Open Wireshark 
2. Have a command prompt open
   * On Kali - type sudo dhclient -r but don't hit enter yet
   * On Windows - type ipconfig /release but don't hit enter yet
3. Start Wireshark capture
4. Hit enter in your command prompt to release your IP
   * On Kali Type sudo dhclient and wait for new DHCP assignment
   * On Windows: ipconfig /renew
6. Stop capture

# Lab Questions: 
* Inspect the capture  and answer the following:
1. How many DHCP packets were exchanged?
   * There were 9 DHCP packets exchanged. 
*** 
<img width="875" height="318" alt="image" src="https://github.com/user-attachments/assets/819f60ff-5bea-44aa-9d53-36ee40cefa1c" />

***

2. Identify the DHCP operation in each packet
   * **Release**: 
   * **Discover**: 
   * **Offer**: 
   * **Request**: 
   * **ACK**: 

***
<img width="176" height="200" alt="image" src="https://github.com/user-attachments/assets/330a1a91-0682-404d-93d3-295f2d84b78b" />

***

3. What is the IP address of the DHCP Server?
   * The DHCP server IP address is **192.168.4.5**.
*** 
<img width="369" height="62" alt="image" src="https://github.com/user-attachments/assets/e97db1f0-e524-4908-8362-f1cc9161754f" />

***
4. What is the Source IP of the Offer packet?
   * The source IP of the offer packet is **192.168.1.252**.
*** 
<img width="955" height="305" alt="image" src="https://github.com/user-attachments/assets/e7de574a-37f1-44e6-8020-9fce6f8ba481" />

***
5. In addition to an IP address, what other configuration information did the DHCP server provide
   * In addition to IP addresses, the DHCP server provided Subnet mask, renewal time value, rebinding time value, IP address lease time, Router, domain name server, domain name, etc. 
*** 
<img width="482" height="464" alt="image" src="https://github.com/user-attachments/assets/3dd797f6-bbd6-4506-8657-2254ce55820e" />

***
