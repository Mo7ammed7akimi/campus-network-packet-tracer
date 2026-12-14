# Verification Plan

Fill in the **Result** column after running each test in Packet Tracer.

| # | Test | Command / action | Expected | Result |
|---|---|---|---|---|
| 1 | Floor1 DHCP | PC0 Desktop > IP Configuration > DHCP | 192.168.20.x, GW .20.1, DNS 192.168.10.2 | TODO |
| 2 | Floor2 DHCP | PC2 > DHCP | 192.168.30.x, GW .30.1 | TODO |
| 3 | Branch DHCP | PC7 > DHCP | 192.168.50.x, GW .50.1, DNS 192.168.10.2 | TODO |
| 4 | Inter-VLAN | PC0 ping PC2 | Success | TODO |
| 5 | Servers | PC0 ping 192.168.10.2 | Success | TODO |
| 6 | DNS | PC0 browser: `www.mytestsite.com` | Web page loads | TODO |
| 7 | Internet | PC0 browser: `google.com` | Google Server page loads | TODO |
| 8 | Branch to main | PC7 ping 192.168.10.2 | Success | TODO |
| 9 | Branch Internet | PC7 browser: `google.com` | Page loads | TODO |
| 10 | Email | Send mail between two users | Delivered | TODO |
| 11 | Printer | Ping Printer_Floor1 from PC0 | Success | TODO |
| 12 | Wireless | Smartphone1 joins `Company_WiFi` | Gets address | TODO |
| 13 | Port-security | Connect another device to a printer port | Port err-disabled | TODO |

## VPN checks

Run a few pings from PC0 to PC7 (first ping may time out), then on **both** ASAs:

```
show running-config crypto map
show crypto map
show crypto ikev1 sa
show crypto ipsec sa
```

Expected: an IKEv1 SA in `MM_ACTIVE`, and `#pkts encaps` / `#pkts decaps` greater than 0.

On the routers:

```
show ip nat translations
show ip route
```

Because Router0 and Router1 route the private networks to each other, a successful
ping alone does not prove the tunnel; check the IPsec counters.
