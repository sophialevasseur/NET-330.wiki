## [Module 15](https://github.com/sophialevasseur/NET-330/wiki/Module-15)

# Task 1: Creating my Packet Tracer Network Layout:
<img width="671" height="521" alt="image" src="https://github.com/user-attachments/assets/17ccc46d-3f66-455a-9454-a5bf98a29a71" />


***

## 1: Cabling Plan
| Device | Connection | Device |
| - | - | - | 
| ISP Router | gig0/0 <--> gig0/0 | Main Campus Border | 
| Main Campus Border | gig0/1 <--> fa0/1 | Main Core | 
| Main Core | fa0/2 <--> fa0/1 | Main West Distribution | 
| Main Core | fa0/3 <--> fa0/1 | Main Central Distribution | 
| Main Core | fa0/4 <--> fa0/1 | Main East Distribution | 
| Main West Distribution | fa0/2 <--> fa0/1 | Main West Edge | 
| Main Central Distribution | fa0/2 <--> fa0/1 | Main Central Edge | 
| Main Central Distribution | fa0/3 <--> fa0/1 | Main Data Center Edge | 
| Main East Distribution | fa0/2 <--> fa0/1 | Main East Edge | 
| PC Clinic West  | fa0 <--> fa0/2 | Main West Edge | 
| PC Counseling West | fa0 <--> fa0/14 | Main West Edge | 
| PC Clinic Central | fa0 <--> fa0/2 | Main Central Edge  | 
| PC Production Data Center | fa0 <--> fa0/2 | Main Data Center Edge | 
| PC Psych East | fa0 <--> fa0/14 | Main East Edge | 







