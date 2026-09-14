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
   * ...
2. Identify the DHCP operation in each packet
   * ...
3. What is the IP address of the DHCP Server?
   * ...
4. What is the Source IP of the Offer packet?
   * ...
5. In addition to an IP address, what other configuration information did the DHCP server provide
   * ...
