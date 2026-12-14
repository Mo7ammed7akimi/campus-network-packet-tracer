# Wireless

Controller: **Wireless LAN Controller0** (WLC-PT), 192.168.10.3, connected to core Fa0/2 (VLAN 10).
APs discover it through the WLC address option (DHCP) and the CAPWAP ports (UDP 5246/5247).

| AP group | WLAN name | SSID |
|---|---|---|
| default-group | Corporate | `Company_WiFi` |
| default-group | Guest | `Guest_WiFi` |

Two lightweight APs (MACs 0001.6497.1A01 and 0002.4A68.C601) are **Online**.
Floor access ports: Floor1 Fa0/10 (VLAN 20), Floor2 Fa0/10 (VLAN 30).

![AP groups](images/wlc-ap-groups.png)

## Not yet documented

- WLAN security type per SSID and any VLAN mapping (Wireless LANs tab) **TODO**
- Branch access point (LAP-PT on Switch_branch) does not appear in the controller and ASA1's DHCP does not provide the WLC address. It likely runs standalone or is not joined. **TODO**
- Guest isolation: see [known-issues.md](known-issues.md).
