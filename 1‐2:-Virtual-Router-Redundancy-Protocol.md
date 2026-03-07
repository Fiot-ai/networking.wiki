# Overview
- Multiple physical routers are tied together to create a virtual router to be used as the gateway for end hosts to reach their destinations
   - VRRP elects a primary based on the router with the highest priority value and that router will be used to forward client traffic out to the internet
   - Routers will continuously send advertisements to let the other know they are still online. As soon as advertisements are dropped/missed, the secondary router takes over the primary role and now all traffic will route to the secondary router (now the primary) instead. 
- Routers communicate advertisements via multicast:
   - IPv4 = 224.0.0.18
   - IPv6 = FF02::12

| VRRPv2 | VRRPv3 |
|---|---|
| IPv4 only | IPv4 & IPv6 |
| Timers in s | Timers in ms |
| Enabled per interface | Enabled globally |

- VRRP Operation
   - In the example below, both routers are in a VRRP group 1 where R1 is configured with the higher priority and so it takes on the VRRP virtual IP and virtual MAC address (the last two digits of the virtual MAC represents the VRRP group number for this VRRP instance). The client PC will then sent all it's traffic to the gateway (the virtual IP which is owned by R1) to reach the rest of the internet. 
   - <img width="1300" height="600" alt="image" src="https://github.com/user-attachments/assets/910f6f84-7e81-46a9-a68e-3fe25a063185" />

***

## Configuring VRRP

