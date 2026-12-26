# Office Network Project

Design of an office network using the single block 192.168.20.0/23, divided with VLSM.

## IP plan

Subnets are given out from largest to smallest, back to back. The gateway of each subnet is its first host address.

| Department | Devices | Network | Mask | Gateway (first host) | Last host | Broadcast | Usable |
|---|---|---|---|---|---|---|---|
| Software | 100 | 192.168.20.0/25 | 255.255.255.128 | 192.168.20.1 | 192.168.20.126 | 192.168.20.127 | 126 |
| Support | 50 | 192.168.20.128/26 | 255.255.255.192 | 192.168.20.129 | 192.168.20.190 | 192.168.20.191 | 62 |
| Marketing | 25 | 192.168.20.192/27 | 255.255.255.224 | 192.168.20.193 | 192.168.20.222 | 192.168.20.223 | 30 |
| HR and Accounts | 12 | 192.168.20.224/28 | 255.255.255.240 | 192.168.20.225 | 192.168.20.238 | 192.168.20.239 | 14 |
| Servers | 10 | 192.168.20.240/28 | 255.255.255.240 | 192.168.20.241 | 192.168.20.254 | 192.168.20.255 | 14 |
| Management | 10 | 192.168.21.0/28 | 255.255.255.240 | 192.168.21.1 | 192.168.21.14 | 192.168.21.15 | 14 |

Usable counts include the gateway.

**Free for growth:** 192.168.21.16 to 192.168.21.255 (240 addresses)


One router connects to one switch over an 802.1Q trunk and routes between the VLANs (router on a stick). Each department box stands for its devices; larger departments need extra access switches.

```mermaid
graph TD
    R1[Router R1] ---|802.1Q trunk| SW1[Switch SW1]
    SW1 --- V10["VLAN 10 Software<br>192.168.20.0/25"]
    SW1 --- V20["VLAN 20 Support<br>192.168.20.128/26"]
    SW1 --- V30["VLAN 30 Marketing<br>192.168.20.192/27"]
    SW1 --- V40["VLAN 40 HR and Accounts<br>192.168.20.224/28"]
    SW1 --- V50["VLAN 50 Servers<br>192.168.20.240/28"]
    SW1 --- V99["VLAN 99 Management<br>192.168.21.0/28"]
```   ## Working

This table shows the subnet working for two departments, Software and Support.
Devices + gateway	Software 	    Support
Next smaller option	6 host bits = 62, too few	5 host bits = 30, too few
Host bits chosen	7 = 126 usable	6 = 62 usable
Prefix and mask	/25, 255.255.255.128	/26, 255.255.255.192
Block size	128	64
Network to broadcast	192.168.20.0 to 192.168.20.127	192.168.20.128 to 192.168.20.191
Gateway and last host	192.168.20.1 and 192.168.20.126	192.168.20.129 and 192.168.20.190
Why it starts there	Largest, so it goes first	Next free address after Software
