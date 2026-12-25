# Office-Network-Project
Design of an office network using the single block 192.168.20.0/23, divided with VLSM.
IP plan

Subnets are given out from largest to smallest, back to back. Each is sized for the devices plus one gateway (the first host).

Department	Devices	Network	Mask	First host	Last host	Broadcast	Usable
Software	100	192.168.20.0/25	255.255.255.128	192.168.20.1	192.168.20.126	192.168.20.127	126
Support	50	192.168.20.128/26	255.255.255.192	192.168.20.129	192.168.20.190	192.168.20.191	62
Marketing	25	192.168.20.192/27	255.255.255.224	192.168.20.193	192.168.20.222	192.168.20.223	30
HR and Accounts	12	192.168.20.224/28	255.255.255.240	192.168.20.225	192.168.20.238	192.168.20.239	14
Servers	10	192.168.20.240/28	255.255.255.240	192.168.20.241	192.168.20.254	192.168.20.255	14
Management	10	192.168.21.0/28	255.255.255.240	192.168.21.1	192.168.21.14	192.168.21.15	14

Free for growth: 192.168.21.16 to 192.168.21.255 (240 addresses): 192.168.21.16/28, 192.168.21.32/27, 192.168.21.64/26, 192.168.21.128/25
