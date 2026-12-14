# VLANs

| VLAN | Name (as configured) | Subnet | Where it exists | Notes |
|---|---|---|---|---|
| 10 | `Basement` (core) / `Management` (Floor1) | 192.168.10.0/24 | Core, Floor1 | Servers and WLC. Name is inconsistent; not used on the floors |
| 20 | `Floor1` | 192.168.20.0/24 | Core, Floor1 | Floor 1 wired clients and the Floor 1 AP |
| 30 | `Floor2` | 192.168.30.0/24 | Core, Floor2 | Floor 2 wired clients and the Floor 2 AP |
| 99 | `Guest_WIFI` | none | Floor1, Floor2 only | **Incomplete**: no SVI, no DHCP pool, no ports, not on the core |

The branch (Switch_branch) uses VLAN 1 only.

## Port roles

**Core (Switch_Multilayer, 3560-24PS)**

| Port | Role |
|---|---|
| Fa0/1 | Local Server, VLAN 10, sticky port-security |
| Fa0/2 | WLC, VLAN 10, sticky port-security |
| Fa0/3 | Routed uplink to ASA0 (172.16.0.2/30) |
| Gi0/1 | 802.1Q trunk to Switch_Floor1 |
| Gi0/2 | 802.1Q trunk to Switch_Floor2 |
| Fa0/4-24 | Shutdown |

**Switch_Floor1 (2960-24TT, VLAN 20)**: Fa0/1-2 PCs, Fa0/10 access point, Fa0/20 shared printer (sticky port-security), Gi0/1 trunk to core, all other ports shut down.

**Switch_Floor2 (2960-24TT, VLAN 30)**: Fa0/1-5 PCs, Fa0/10 access point, Fa0/20 shared printer (sticky port-security), Gi0/1 trunk to core, all other ports shut down.

**Switch_branch (2960-24TT, VLAN 1)**: Fa0/1-5 and Fa0/10 active (PCs, ASA1 uplink, access point), Fa0/20 Printer2 (sticky port-security), Gi ports shut down.

## Inter-VLAN routing and DHCP relay

The core has `ip routing` and SVIs for VLANs 10, 20 and 30. VLANs 20 and 30
use `ip helper-address 192.168.10.2` so clients get addresses from the Local Server.
