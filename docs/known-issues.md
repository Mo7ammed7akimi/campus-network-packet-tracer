# Known Issues and Recommended Fixes

| # | Issue | Impact | Recommended fix |
|---|---|---|---|
| 1 | `crypto map OUTSIDE_MAP interface outside` was missing; after adding it the ASA warned `crypto map has incomplete entries` | VPN may not be established; traffic may cross in clear text | Check `show crypto map`; verify peer, ACL and transform set on both ASAs; confirm IPsec counters |
| 2 | Guest VLAN 99 is incomplete (not on core, no SVI, no DHCP pool, no ports) | Guest Wi-Fi is not isolated | Create VLAN 99 and SVI on core, add `Guest_Pool`, map the Guest WLAN to VLAN 99, apply `GUEST_ISOLATION` inbound on Vlan99 |
| 3 | `GUEST_ISOLATION` ACL is not applied to any interface | No effect | Apply to the guest SVI only. Applying it to Vlan20/30 would block staff access to the servers |
| 4 | VLAN 10 named `Basement` on core, `Management` on Floor1, absent on Floor2 | Inconsistent | Use one name (for example `Servers`) and remove it from floor switches |
| 5 | Trunks allow all VLANs | Unneeded VLANs on the links | `switchport trunk allowed vlan 20,99` (Floor1), `30,99` (Floor2) and the same on the core ports |
| 6 | Router edge routes carry 192.168.x.x across the ISP segment | Inter-site traffic works without the VPN | Acceptable for a lab; verify encryption using IPsec counters |
| 7 | ASA `OUTSIDE_IN` ACLs permit the whole remote private range | Broader than needed | Remove, or restrict to required services (VPN traffic bypasses it by default) |
| 8 | Default hostnames (`Router`, `ciscoasa`, `Switch`) | Hard to tell configs apart | Rename: Router0, Router1, ASA0, ASA1, ISP |
| 9 | Floor switches have no management IP | Console-only management | Optional: management SVI and SSH |
| 10 | VTY lines use `login` with no password | Remote login unusable | Set a VTY password or use SSH |
| 11 | No enable secret on any device | Lab only | Add `enable secret` before any real use |
| 12 | Branch access point not joined to the WLC; ASA1 DHCP lacks the WLC option | Branch Wi-Fi is not centrally managed | Document as standalone, or add WLC reachability |
| 13 | Unused object `SELANGOR_SUBNET` on ASA0 | Cosmetic | Remove |
| 14 | Diagram text says ASA0 does "Dynamic PAT" | Documentation mismatch | Update the diagram note: ASA = identity NAT, routers = PAT |

## Security notes

Pre-shared keys and passwords were removed from this repository. Rotate any
credential that was ever used outside a lab.
