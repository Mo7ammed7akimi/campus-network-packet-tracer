# Local Server Services (192.168.10.2)

## DHCP

| Pool | Gateway | DNS | Start | Mask | Max users | WLC |
|---|---|---|---|---|---|---|
| `serverPool` | 192.168.10.1 | 192.168.10.2 | 192.168.10.10 | 255.255.255.0 | 10 | 192.168.10.3 |
| `Floor1_Pool` | 192.168.20.1 | 192.168.10.2 | 192.168.20.10 | 255.255.255.0 | 20 | 192.168.10.3 |
| `Floor2_Pool` | 192.168.30.1 | 192.168.10.2 | 192.168.30.10 | 255.255.255.0 | 20 | 192.168.10.3 |

![DHCP](images/local-server-dhcp.png)

Floors reach the server via `ip helper-address 192.168.10.2` on the core SVIs.
The branch uses its own DHCP server on ASA1 (192.168.50.10-200).

## DNS

| Name | Type | Address |
|---|---|---|
| google.com, www.google.com | A | 8.8.8.8 |
| mytestsite.com, www.mytestsite.com, mail.mytestsite.com | A | 192.168.10.2 |

![DNS](images/local-server-dns.png)

## Email

SMTP and POP3 enabled. Domain `mytestsite.com`. Users: `mohammed`, `nur`, `awsan`
(passwords not published; use `<EMAIL_PASSWORD>`).

![Email](images/local-server-email.png)

## Web and FTP

**TODO:** add the HTTP and FTP service settings (screenshots from the Services tab).
