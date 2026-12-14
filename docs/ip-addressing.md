# IP Addressing

## Subnets

| Network | Purpose | Gateway | Notes |
|---|---|---|---|
| 192.168.10.0/24 | VLAN 10 Basement (servers, WLC) | 192.168.10.1 (core SVI) | Local Server .2, WLC .3 |
| 192.168.20.0/24 | VLAN 20 Floor 1 | 192.168.20.1 (core SVI) | DHCP `Floor1_Pool` |
| 192.168.30.0/24 | VLAN 30 Floor 2 | 192.168.30.1 (core SVI) | DHCP `Floor2_Pool` |
| 192.168.50.0/24 | Selangor branch LAN | 192.168.50.1 (ASA1 Gi1/1) | DHCP from ASA1 .10-.200 |
| 172.16.0.0/30 | Core to ASA0 | | Core .2, ASA0 .1 |
| 10.0.0.0/30 | ASA0 to Router0 | | ASA0 .1, Router0 .2 |
| 10.0.0.4/30 | ASA1 to Router1 | | ASA1 .5, Router1 .6 |
| 8.8.8.0/24 | "Internet" / ISP segment | | Router0 .1, Router1 .2, Google Server .8 |

> 8.8.8.0/24 is a real public range reused for the lab's simulated Internet.
> It is only used inside Packet Tracer.

## Device interfaces

| Device | Interface | Address | Connected to |
|---|---|---|---|
| Multilayer Switch (3560) | Fa0/3 (routed) | 172.16.0.2/30 | ASA0 Gi1/1 |
| | Vlan10 | 192.168.10.1/24 | |
| | Vlan20 | 192.168.20.1/24 | helper 192.168.10.2 |
| | Vlan30 | 192.168.30.1/24 | helper 192.168.10.2 |
| ASA0 | Gi1/1 `inside` | 172.16.0.1/30 | Core |
| | Gi1/2 `outside` | 10.0.0.1/30 | Router0 Gi0/0 |
| Router0 | Gi0/0 (NAT inside) | 10.0.0.2/30 | ASA0 |
| | Gi0/1 (NAT outside) | 8.8.8.1/24 | ISP switch |
| Router1 | Gi0/0 (NAT inside) | 10.0.0.6/30 | ASA1 |
| | Gi0/1 (NAT outside) | 8.8.8.2/24 | ISP switch |
| ASA1 | Gi1/1 `inside` | 192.168.50.1/24 | Switch_branch |
| | Gi1/2 `outside` | 10.0.0.5/30 | Router1 Gi0/0 |
| Local Server | Fa0 | 192.168.10.2/24 | Core Fa0/1 |
| WLC | Gi0 | 192.168.10.3/24 | Core Fa0/2 |
| Google Server | Fa0 | 8.8.8.8/24, no gateway | ISP switch |
| Printer2 | Fa0 | 192.168.50.3 (static) | Switch_branch Fa0/20 |

## Routing summary

| Device | Static routes |
|---|---|
| Core | `0.0.0.0/0` via 172.16.0.1 |
| ASA0 | `0.0.0.0/0` via 10.0.0.2 (outside); `192.168.0.0/16` via 172.16.0.2 (inside); `192.168.50.0/24` via 10.0.0.2 (outside) |
| Router0 | `192.168.0.0/16` via 10.0.0.1; `10.0.0.4/30` and `192.168.50.0/24` via 8.8.8.2 |
| Router1 | `192.168.50.0/24` via 10.0.0.5; `10.0.0.0/30` and `192.168.0.0/16` via 8.8.8.1 |
| ASA1 | `0.0.0.0/0` via 10.0.0.6 (outside) |

Routing is static only. The edge routers carry each other's private
192.168.x.x networks, so inter-site traffic can flow even without the VPN
(see [known issues](known-issues.md)).
