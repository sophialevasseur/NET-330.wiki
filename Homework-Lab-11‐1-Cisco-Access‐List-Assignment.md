## [Module 10](https://github.com/sophialevasseur/NET-330/wiki/Module-10)

# CISCO ACL Lab

## Objective:
In this lab, we will be using the guided Packet Tracer Activity to practice using standard and extended named access lists.


[EXT-ACL.pka](https://champlain.instructure.com/courses/2682564/files/407188627/download?wrap=1)[Download EXT-ACL.pka](https://champlain.instructure.com/courses/2682564/files/407188627/download?download_frd=1)

The Activity in the above file will provided guidance and some walkthrough instructions.  Below are the specific goals for our class lab.

## Important Notes

NOTE:
   1. There is a Typo in the Activity File - PC5's IP starts with 192.168 (there is a typo that says 192.169...)
   2. Enable password is: cisco
   3. Skip Step 4 (VTY line)
   4. ISP network is 200.200.200.0/24

## Lab Goals

### 1. Ping the various PCs and Servers to ensure connectivity
<img width="358" height="608" alt="image" src="https://github.com/user-attachments/assets/f1b4c792-93fd-4478-8acc-a07828a2cecc" />

### 2.  Block the 192.168.11.0/24 network from entering (inbound serial 0/0/0) on Router 3 using a Standard ACL
* Rr is a typo - should be R2
* PC3 (192.168.11.10) should not be able to ping PC5 (192.168.30.10
* PC1 should be able to ping PC5

### 3. Block network 192.168.10.0/24 from reaching the Internet.

   * On Router 2 serial 0/0/0, use an Extended ACL to prevent outbound packets from 192.168.10.0/24 from reaching the ISP address 200.200.200.1 
   * PC1 should not be able to ping 200.200.200.1
   * PC1 should be able to ping everything else

### 4. Skip VTY exercise

### 5. Complete 2  out of 3 Additional Configurations (listed as Bonus Tasks in .pka) using Extended Access Lists on the appropriate router

* ISP Network is 200.200.200.0/24
* Web is TCP port 80
   * ping should fail to browser from PC's
   * To test Web, you can use the PC Desktop "Web Browser" and go to 192.168.20.201
* Mail is TCP port 25
   * To test Mail access from a PC:
      * go to the PC command line
      * Telnet 192.168.20.200 25
      * Will show "Trying 192.168.20.200...Open" if port is open
      * Ctrl and the "]" key will cancel telnet









