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

## Web (HTTP/HTTPS)

| Setting | Value |
|---|---|
| HTTP | On |
| HTTPS | On |
| Server | Local Server (192.168.10.2) |
| Name resolution | `mytestsite.com` and `www.mytestsite.com` resolve to 192.168.10.2 via the local DNS records |

Files in the File Manager are the Packet Tracer defaults: `index.html`, `helloworld.html`, `image.html`, `copyrights.html` and `cscoptlogo177x111.jpg`. Clients can browse to `http://www.mytestsite.com` to confirm DNS and web access.

![HTTP](images/local-server-http.png)

## FTP

| Setting | Value |
|---|---|
| Service | On |
| Server | Local Server (192.168.10.2) |

| User | Password | Permissions |
|---|---|---|
| `Mohammed` | `<FTP_PASSWORD>` | Read, Write, Delete, Rename, List (RWDNL) |
| `Nur` | `<FTP_PASSWORD>` | Read only (R) |
| `cisco` | `<FTP_PASSWORD>` | Read, Write, Delete, Rename, List (RWDNL) |

The file list on the server holds the default Packet Tracer IOS and ASA images (for example `asa842-k8.bin` and `asa923-k8.bin`). These can be used for TFTP/FTP backup and restore tests. Passwords are not published in this repository.
