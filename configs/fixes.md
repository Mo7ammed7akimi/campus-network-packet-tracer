# Recommended Changes (not yet applied)

## Rename devices
```
! ASA
hostname ASA0        (ASA1 on the branch firewall)
! Routers
hostname Router0     (Router1)
! ISP switch
hostname ISP
```

## Complete the guest VLAN (core switch)
```
vlan 99
 name Guest_WiFi
interface Vlan99
 ip address 192.168.99.1 255.255.255.0
 ip helper-address 192.168.10.2
 ip access-group GUEST_ISOLATION in
```
Also: add a `Guest_Pool` (192.168.99.0/24, gateway 192.168.99.1, DNS 192.168.10.2)
on Local Server and map the Guest WLAN to VLAN 99 on the WLC if Packet Tracer allows it.

## Restrict trunks
```
! Switch_Floor1 Gi0/1 and core Gi0/1
switchport trunk allowed vlan 20,99
! Switch_Floor2 Gi0/1 and core Gi0/2
switchport trunk allowed vlan 30,99
```

## Standardize VLAN 10 name
```
vlan 10
 name Servers
```

## VPN verification
```
show running-config crypto map
show crypto map
show crypto ikev1 sa
show crypto ipsec sa
```
