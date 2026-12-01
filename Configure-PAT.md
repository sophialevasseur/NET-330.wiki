## [Main Doc](https://github.com/sophialevasseur/NET-330/wiki/FA2022%E2%80%90Final-Project-Part-2)

### Main Border: 
```
enable
conf t
access-list 1 permit 172.16.0.0 0.0.255.255
ip nat inside source list 1 interface g0/0 overload
end
write memory
```
<img width="416" height="130" alt="image" src="https://github.com/user-attachments/assets/55267ba4-7039-42c3-9dd3-c1cd5740299a" />

***

### North Distribution
```
enable
conf t
interface vlan 210
ip nat inside
interface vlan 220
ip nat inside
interface vlan 230
ip nat inside
interface vlan 1
ip nat outside
no shutdown
exit
access-list 1 permit 172.16.0.0 0.0.255.255
ip nat inside source list 1 interface vlan 1 overload
end
write memory
```
<img width="440" height="258" alt="image" src="https://github.com/user-attachments/assets/ebc007d7-e524-4984-b2f2-eaca317ebc71" />

***

### South Distribution
```
enable
conf t
interface vlan 110
ip nat inside
interface vlan 120
ip nat inside
interface vlan 130
ip nat inside
interface vlan 1
ip nat outside
no shutdown
exit
access-list 1 permit 172.16.0.0 0.0.255.255
ip nat inside source list 1 interface vlan 1 overload
end
write memory
```
<img width="433" height="276" alt="image" src="https://github.com/user-attachments/assets/d1e35ad3-2cc9-4988-8761-8caa0127c499" />


# Final Check
### North PC reaches web server on main
<img width="374" height="206" alt="image" src="https://github.com/user-attachments/assets/0338ad18-6f90-4890-89aa-f13fadc46098" />


### South PC reaches web server on main
<img width="331" height="193" alt="image" src="https://github.com/user-attachments/assets/a979abda-83a1-4e88-be4a-5b3abe4db71f" />
