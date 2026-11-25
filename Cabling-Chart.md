## [Back to Final Project Part 1](https://github.com/sophialevasseur/NET-330/wiki/FA2022%E2%80%90Final-Project-Part-1-Instructions)
### ❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️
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
### ❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️❄️