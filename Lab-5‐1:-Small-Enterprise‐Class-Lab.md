## [Module 5](https://github.com/sophialevasseur/NET-330/wiki/Module-5)

# 🌲I. Design🌲

## 1. Plan you IP Address/Subnet scheme:
* You will use 10.20.0.0/16 as your base network
* Create a table for your IP subnets that includes
   * Network Address, Subnet Mask, VLAN ID, Host Ranges, Default Gateway (Router) and DHCP pool ranges
* You need to include the following subnets:
   * Default Subnet (VLAN 1) used for networking services such as DHCP and DNS (150 IP's)
   * "Clinic" VLAN used for Dr.'s and Nurses (300 IP's)
   * "Visitor" VLAN used by patients and guests (300 IP's)
   * "Office" VLAN used for administrative staff (300 IP's)
   * "Counseling" VLAN used by mental health practice (150 IPs)
SUBMIT: Subnet Table

| VLAN Name | Network Address | Subnet Mask | CIDR Notation | VLAN ID | Host Ranges | Default Gateway (Router) | DHCP pool ranges | 
| - | - | - | - | - | - |  - | - |
| Clinic | 10.20.0.0 | 255.255.254.0 | /23 | 100 | 10.20.0.1 - 10.20.1.254 |  10.20.0.1 | 10.20.1.100 - 10.20.1.150 |
| Visitor | 10.20.2.0 | 255.255.254.0 | /23 | 110 | 10.20.2.1 - 10.20.3.254 |  10.20.2.1 | 10.20.3.100 - 10.20.3.150 |
| Office | 10.20.4.0 | 255.255.254.0 | /23 | 120 | 10.20.4.1 - 10.20.5.254 |  10.20.4.1 | 10.20.5.100 - 10.20.5.150 |
| Counceling | 10.20.6.0 | 255.255.255.0 | /24 | 130 | 10.20.6.1 - 10.20.6.254 | 10.20.6.1 | 10.20.6.100 - 10.20.6.150 |
| Default | 10.20.7.0 | 255.255.255.0 | /24 | 1 | 10.20.7.1 - 10.20.7.254 | 10.20.7.1 | 10.20.7.100 - 10.20.7.150 |

