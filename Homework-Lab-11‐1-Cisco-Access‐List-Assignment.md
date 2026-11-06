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

***

### 2.  Block the 192.168.11.0/24 network from entering (inbound serial 0/0/0) on Router 3 using a Standard ACL
* Rr is a typo - should be R2
* PC3 (192.168.11.10) should not be able to ping PC5 (192.168.30.10
* PC1 should be able to ping PC5

1. On router 3, run the below commands:
```
enable
conf t
ip access-list standard STND-1
deny 192.168.11.0 0.0.0.255
permit any
exit
interface Serial0/0/0
ip access-group STND-1 in
end
```
<img width="343" height="161" alt="image" src="https://github.com/user-attachments/assets/cb4c19e0-318b-4020-8107-f751a37fae37" />

*** 

2. To prove the commands worked on router 3, use the command `show access-lists`.
<img width="200" height="74" alt="image" src="https://github.com/user-attachments/assets/409eff75-c128-4944-92c0-ab692f2607c8" />

3. PC3 should not be able to ping PC5
<img width="324" height="205" alt="image" src="https://github.com/user-attachments/assets/fb92218b-3644-4a08-a76c-cbec88717f7d" />

4. PC1 should be able to ping PC5
<img width="344" height="207" alt="image" src="https://github.com/user-attachments/assets/9849e1e4-ab8e-4c79-b448-788742a58c5d" />

***

### 3. Block network 192.168.10.0/24 from reaching the Internet.
   * On Router 2 serial 0/0/0, use an Extended ACL to prevent outbound packets from 192.168.10.0/24 from reaching the ISP address 200.200.200.1 
   * PC1 should not be able to ping 200.200.200.1
   * PC1 should be able to ping everything else

1. Run the following config on router 2:
```
enable
conf t
ip access-list extended EXTEND-1
deny ip 192.168.10.0 0.0.0.255 host 200.200.200.1
permit ip any any
exit
interface Serial0/0/0
ip access-group EXTEND-1 out
end
```
<img width="366" height="150" alt="image" src="https://github.com/user-attachments/assets/822828ea-8b7d-4ec2-9fe8-b6c29a1f5fba" />

2. `show access-lists` command output:
<img width="299" height="74" alt="image" src="https://github.com/user-attachments/assets/3f33a7d8-61d0-481d-b94d-3197b5406dd5" />

3. PC1 should not be able to ping 200.200.200.1
<img width="319" height="221" alt="image" src="https://github.com/user-attachments/assets/fe23b8ca-39a4-4c09-8e51-e7aa8a5accb0" />

***

### 4. Skip VTY exercise

***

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

1. On Router 1, enable and check the access-lists: 
```
enable 
conf t
ip access-list extended SERVERS
permit tcp any host 192.168.20.201 eq 80
deny ip any host 192.168.20.201
permit tcp any host 192.168.20.200 eq 25
deny ip any host 192.168.20.200
permit ip any any
exit
interface FastEthernet0/0
ip access-group SERVERS out
end
```
<img width="329" height="183" alt="image" src="https://github.com/user-attachments/assets/6167e776-8e7a-4ced-834b-689cac62965e" />


2. Testing the web on PC1 (should not work)
* Command Line
<img width="326" height="134" alt="image" src="https://github.com/user-attachments/assets/3042185d-1f06-4d07-bb33-f0e38463c5d5" />

***

3. Web Browser: 
<img width="532" height="184" alt="image" src="https://github.com/user-attachments/assets/68e0ae9b-b677-4dc1-bd50-e9829269f7b7" />

4. Mail Test: 
<img width="329" height="155" alt="image" src="https://github.com/user-attachments/assets/c5e5d8d2-f960-4dd0-9c03-53c4b66eecc3" />

5. R1 show access-lists:
<img width="341" height="116" alt="image" src="https://github.com/user-attachments/assets/1a6cf8df-e120-49bb-ad9f-85a7823eb157" />


6. Completed lab: 
<img width="484" height="407" alt="image" src="https://github.com/user-attachments/assets/8cf6230a-24f3-4148-af16-5a3c39034774" />
