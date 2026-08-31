# Lab instructions
***
<img width="502" height="305" alt="{13F2E9EC-2320-42A6-A534-A26E062CCEFF}" src="https://github.com/user-attachments/assets/34ccd334-7ca3-492a-834a-0b8e8511c96c" />

***

### Set up: 
* Open up Packet Tracer and drag the following onto the workspace:

***
<img width="602" height="353" alt="{05766FD1-9531-41D4-8689-7EDAB5D7F12D}" src="https://github.com/user-attachments/assets/fe849465-c439-4de8-962b-191a57d2f597" />

***

### Connections: 
1. Use "Straight Through" Cables to connect laptop/server to switches and switches to router (FastEthernet ports on Router) and pay attention to the interfaces you use.
2. Subnet for Foster is 192.168.3.0/24 
  * Subnet for Skiff is 192.168.1.0/24
3. Configure appropriate IP's on the router FastEthernet Interfaces
4. Configure appropriate IP's on the Laptop and server
5. On the switches make sure the vlan is access and a different vlan number than your other switch. 
6. Ping server from laptop

_**Submit**_: screenshot of successful ping

***
<img width="454" height="362" alt="{7F22BB6A-FFEC-4216-B1EC-D3AA50D026FD}" src="https://github.com/user-attachments/assets/1881dbe6-59a0-4eb0-8499-b96071a755e1" />

***

### Traffic Analysis in Packet Tracer
1. Go into "Simulation Mode" in Packet Tracer (stopwatch on lower right)
2. From Laptop - open up "web Browser" on Laptop Desktop
3. Enter the IP address of server and hit "go"
4. Use Capture/Forward to send to packets hop-by-hop
5. Complete the TCP Handshake and the HTTP Request
6. Review Packet Details under the Simulation Panel

_**SUBMIT**_: Screenshot of Details of a HTTP packet

***
<img width="542" height="310" alt="{EE7F4816-F7DA-4327-B03D-29925DEB222C}" src="https://github.com/user-attachments/assets/ecd92dc3-7e1b-4e0e-a3e1-741425f5ce11" />

***

### Practice Saving Router config
1. Go back to Real-Time mode (clock)
2. From Router: Config Tab: Save NVRAM
3. Power Off Router- use power button on physical tab
4. Power back on
5. Use Fast Forward button to get links back
6. Check router config to make sure Interface IP's are still there