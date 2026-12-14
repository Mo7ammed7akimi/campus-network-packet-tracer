# Security, NAT and VPN

## Layer-2 security

- Sticky MAC port-security on printer ports (Floor1 Fa0/20, Floor2 Fa0/20, branch Fa0/20) and on the server and WLC ports of the core.
- PortFast on access ports; all unused ports administratively shut down.
- Guest ACL `GUEST_ISOLATION` is defined on the core but **not applied** (see known issues).

## Firewalls (ASA 5506-X)

| | ASA0 (main) | ASA1 (Selangor) |
|---|---|---|
| inside | Gi1/1, 172.16.0.1/30, level 100 | Gi1/1, 192.168.50.1/24, level 100 |
| outside | Gi1/2, 10.0.0.1/30, level 0 | Gi1/2, 10.0.0.5/30, level 0 |
| Default route | via 10.0.0.2 | via 10.0.0.6 |
| Inspection | dns, ftp, icmp, tftp (global policy) | same |
| DHCP server | none | 192.168.50.10-200, DNS 192.168.10.2 |

## NAT design

| Device | NAT | Purpose |
|---|---|---|
| ASA0 | Identity NAT: `nat (inside,outside) static 192.168.0.0` on `MAIN_SUBNETS` | NAT exemption: keeps source addresses unchanged |
| ASA1 | Identity NAT on `SELANGOR_LOCAL` (192.168.50.0/24) | Same |
| Router0 | `ip nat inside source list 101 interface Gi0/1 overload` | PAT for Internet access; ACL 101 denies traffic towards 192.168.50.0/24 and permits 192.168.0.0/16 |
| Router1 | Same, ACL 101 for 192.168.50.0/24, denying 192.168.0.0/16 | PAT for the branch |

> The diagram text originally described ASA0 as "Dynamic PAT". The configuration
> shows static identity NAT on the ASA, with PAT done on the routers.

Router ACL 101 on each router has a `deny` for the other site's LAN so that
inter-site traffic is not translated.

## Site-to-site IPsec VPN (IKEv1)

| Parameter | Value |
|---|---|
| Peers | ASA0 outside 10.0.0.1 <-> ASA1 outside 10.0.0.5 |
| Crypto ACL (ASA0) | `192.168.0.0/16` -> `192.168.50.0/24` |
| Crypto ACL (ASA1) | `192.168.50.0/24` -> `192.168.0.0/16` |
| IKE policy 10 | AES, pre-shared key, DH group 2 |
| IPsec transform set | `ESP_AES_SHA` (esp-aes, esp-sha-hmac) |
| Crypto map | `OUTSIDE_MAP 10` |
| Pre-shared key | `<PRE_SHARED_KEY>` (not stored in the repo) |

The original configs were missing `crypto map OUTSIDE_MAP interface outside`.
It was added on the ASA, which returned `WARNING: crypto map has incomplete entries`.

**TODO:** confirm the tunnel with `show crypto ikev1 sa` and `show crypto ipsec sa`
(non-zero encaps/decaps). Record the result in [verification.md](verification.md).
