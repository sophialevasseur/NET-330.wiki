## [Module 3](https://github.com/sophialevasseur/NET-330/wiki/Module-3)

* As we have seen in class, DHCP is a critical service for Enterprise Networking.  As a result of this importance, it can also raise some security concerns.  For this assignment:
   1. Research DHCP security and identify at least 3 potential security issues with DHCP
   2. For each issue, write a paragraph or more describing the vulnerability/risk and how an attacker could exploit it.
   3. For each issue, also write a paragraph or more on defensive measures that can reduce the risk.
   4. Use references to support your findings
* Format: 12-point, one-inch margin word document with proper APA citations.

# Potential Security Issue 1: _**Spoofing**_
### Write a paragraph or more describing the vulnerability/risk and how an attacker could exploit it.
* Rogue DHCP Server Setup
* Man-in-the-Middle (MITM) Positioning
* DNS Redirection
* Credential & Data Interception
* Denial of Service (DoS) via IP Pool Exhaustion
* Network Segmentation Bypass
* Persistence & Lateral Movement
* Lack of Detection


### Write a paragraph or more on defensive measures that can reduce the risk.
* DHCP Snooping on switches (trusted vs. untrusted ports)
* Dynamic ARP Inspection (DAI)
* Port Security to limit MAC addresses per port
* 802.1X network access control
* VLAN segmentation
* Monitoring/alerting for unexpected DHCP server activity

# Potential Security Issue 2: _**Man-in-the-middle attack**_
### Write a paragraph or more describing the vulnerability/risk and how an attacker could exploit it.
* Gateway Hijacking
* DNS Server Hijacking
* Traffic Interception & Sniffing
* SSL/TLS Stripping
* Selective Packet Manipulation
* Session Hijacking
* Race Condition Exploitation
* Persistence Across Reboots
* Difficult Detection

### Write a paragraph or more on defensive measures that can reduce the risk.
* DHCP Snooping — switches only allow DHCP server responses from trusted/authorized ports
* Dynamic ARP Inspection (DAI) — prevents the ARP spoofing often used alongside DHCP MITM to maintain the intercept
* Port Security / MAC filtering — limits which devices can respond on a switch port
* 802.1X Network Access Control — requires authentication before a device can communicate on the network
* Static DHCP reservations / IP-MAC binding for critical hosts
* End-to-end encryption (HTTPS, VPN) — limits the value of intercepted traffic even if MITM succeeds
* Network monitoring for duplicate DHCP servers or anomalous gateway announcements

# Potential Security Issue 3: DHCP Starvation
### Write a paragraph or more describing the vulnerability/risk and how an attacker could exploit it.
* IP Pool Exhaustion
* MAC Address Spoofing at Scale
* Denial of Service (DoS) for Legitimate Clients
* Precursor to Rogue DHCP Server Attacks
* Lease Time Manipulation
* Disruption of Network Operations
* Resource Exhaustion on the DHCP Server Itself
* Low Skill Barrier

### Write a paragraph or more on defensive measures that can reduce the risk.
* Port Security — limit the number of MAC addresses allowed per switch port (e.g., 1–2), directly blocking mass MAC spoofing
* DHCP Snooping with Rate Limiting — caps the number of DHCP messages per port/time interval
* 802.1X Network Access Control — requires device/user authentication before any traffic (including DHCP) is allowed
* Dynamic ARP Inspection (DAI) — complements DHCP snooping to catch related spoofing attempts
* Lease Monitoring & Alerting — flag abnormal spikes in lease requests or pool utilization
R* educing Lease Times (in high-risk environments) — limits how long an exhausted pool stays unavailable, though this is a partial mitigation at best

# Resources: 
### Spoofing
* [What is DHCP Spoofing? How It Works & Examples](https://www.akamai.com/glossary/what-is-dhcp)
* [DHCP Spoofing](https://www.cisa.gov/eviction-strategies-tool/info-attack/T1557.003)
* [Adversary-in-the-Middle: DHCP Spoofing](https://attack.mitre.org/techniques/T1557/003/)

### Man-in-the-middle Attacks
* [What is a Man in the Middle (MiTM) Attack? Types and Security Best Practices](https://www.vaadata.com/en/blog/what-is-a-man-in-the-middle-mitm-attack-types-and-security-best-practices/)
* [Man-in-the-middle attack](https://www.ionos.com/digitalguide/server/security/man-in-the-middle-attack-an-overview-of-attack-patterns/)

### DHCP Starvation
* [What is a DHCP Starvation Attack?](https://www.cbtnuggets.com/blog/technology/networking/what-is-a-dhcp-starvation-attack)
* [DHCP Starvation Attack](https://www.prosec-networks.com/en/blog/dhcp-starvation-attack/)