# Campus Network: Main Branch + Selangor Branch (Cisco Packet Tracer)

A two-site enterprise network lab built in Cisco Packet Tracer: a main site with a
firewall, a layer-3 core, two floors, servers and wireless, plus a remote branch
(Selangor) connected across a simulated ISP with a site-to-site IPsec VPN design.

![Topology](topology/topology.png)

## Highlights

| Area | What is implemented |
|---|---|
| Core | Layer-3 switch (3560) with inter-VLAN routing, DHCP relay, default route to ASA0 |
| VLANs | VLAN 10 Basement/Servers, VLAN 20 Floor1, VLAN 30 Floor2 (VLAN 99 Guest defined on floors, not completed) |
| Services | Local Server: DHCP (3 pools), DNS, Email (SMTP/POP3), Web, FTP |
| Wireless | Wireless LAN Controller with two SSIDs (`Company_WiFi`, `Guest_WiFi`) and lightweight APs |
| Security | Cisco ASA 5506-X at each site, port-security (sticky MAC) on printer and server ports, unused ports shut down |
| NAT | Identity NAT (NAT exemption) on the ASAs, PAT on the edge routers |
| WAN | Router0, ISP switch, Router1, simulated Internet (Google Server 8.8.8.8) |
| VPN | IKEv1 site-to-site IPsec between ASA0 and ASA1 (verification pending, see [known issues](docs/known-issues.md)) |

## Repository layout

```
.
├── README.md
├── docs/
│   ├── ip-addressing.md     Subnets, link networks, device addresses
│   ├── vlans.md             VLAN plan and port assignments
│   ├── security-nat-vpn.md  ASA, NAT and IPsec design
│   ├── services.md          DHCP, DNS, email on Local Server
│   ├── wireless.md          WLC, SSIDs, access points
│   ├── verification.md      Test plan and commands
│   ├── known-issues.md      Open issues and recommended fixes
│   └── images/              Screenshots of server and WLC settings
├── configs/                 Sanitized running-configs (see note below)
│   └── fixes.md             Recommended changes not yet applied
└── topology/
    └── topology.png
```

Add your Packet Tracer file as `topology/campus.pkt` before pushing.

## Config note

Files in `configs/` are `show running-config` output captured from the lab.
Secrets are replaced with placeholders (`<PRE_SHARED_KEY>`, `<EMAIL_PASSWORD>`).
Hostnames are shown as captured (several are still the defaults `Router`,
`ciscoasa` and `Switch`); the device name for each file is in its header comment.

## Status

Documented from captured configs and screenshots. Items that were not verified
are marked **TODO** in the docs. Start with [docs/known-issues.md](docs/known-issues.md).

## Tools

Cisco Packet Tracer (8.x or later recommended for ASA 5506-X and WLC-PT support).
