## [Main Doc](https://github.com/sophialevasseur/NET-330/wiki/FA2022%E2%80%90Final-Project-Part-2)

# Adding the web server

### 1. On the main hospital data center edge, we are going to add a server called Main web server, and give it appropriate addressing. 
<img width="133" height="194" alt="image" src="https://github.com/user-attachments/assets/0f52791e-79ad-4529-9fca-39bccf59e587" />

***

### 2. On Main web server, open Services > HTTP > HTTP **On**
<img width="272" height="185" alt="image" src="https://github.com/user-attachments/assets/59d86b05-261b-42db-848c-6e5b8ce0b3ea" />

***

### 3. Ping server from another PC to ensure conectivity
<img width="326" height="227" alt="image" src="https://github.com/user-attachments/assets/f236f223-a2f4-4beb-8fa6-c55a7c39fcc6" />

***

### 4. Configure Static NAT on the Main Campus Border
```
enable
conf t
interface g0/1
ip nat inside
interface g0/0
ip nat outside
exit
ip nat inside source static 172.16.13.20 152.16.10.20
end
write memory
```
<img width="433" height="179" alt="image" src="https://github.com/user-attachments/assets/998eadef-5eb5-4c8a-afcb-8b0a12649115" />


# Checks
### Main border:
<img width="416" height="144" alt="image" src="https://github.com/user-attachments/assets/daa4f197-bd1a-4c70-bff7-0276e56bc005" />

***

### ISP:
<img width="366" height="121" alt="image" src="https://github.com/user-attachments/assets/8c8a3223-061a-4ab9-9329-809a4feafdcb" />





