# Configuration evidence

## Live router configuration

Packet Tracer 9.0.0 showed the following settings from the supplied simulation.

| Device and interface | IPv4 address | DHCP relay | Inbound ACL |
| --- | --- | --- | --- |
| Campus Gi0/0.10 (802.1Q VLAN 10) | 192.168.10.1/24 | 192.168.10.3 | None shown |
| Campus Gi0/0.20 (802.1Q VLAN 20) | 192.168.20.1/24 | 192.168.10.10 | SECURE_ADMIN |
| Campus Gi0/0.30 (802.1Q VLAN 30) | 192.168.30.1/24 | 192.168.10.10 | SECURE_ADMIN |
| Campus Gi0/1 | 10.0.0.1/30 | — | None shown |
| Branch Gi0/1 | 10.0.0.2 on the shared WAN | — | Unchecked |
| Branch Gi0/0 | 192.168.40.1 on the branch LAN | — | Unchecked |

Campus OSPF process 1 matches all three campus /24s and 10.0.0.0/30 in area 0. Branch process 1 lists those same statements plus 192.168.40.0/24 in area 0. Its router ID is 192.168.40.1.

The DHCP server has a static address of 192.168.10.10/24 and a default gateway of 192.168.10.1. The Admin relay target differs from this server address.

The campus router applies the following named ACL in this order.

```text
ip access-list extended SECURE_ADMIN
 permit icmp any 192.168.10.0 0.0.0.255 echo-reply
 deny icmp 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255 echo
 deny icmp 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255 echo
 permit ip any any
```

ACL 101 is defined in the campus running configuration. The checked campus subinterfaces use SECURE_ADMIN where an inbound filter is present. The applied list permits remaining IP traffic after the specified ICMP matches.

## Historical routing evidence

The page 12 routing capture shows three connected campus /24s on Gi0/0.10, Gi0/0.20 and Gi0/0.30. It also shows a connected WAN on Gi0/1, a FULL/DR OSPF neighbor at 10.0.0.2 and an OSPF route to the branch network via that neighbor. The report text describes 802.1Q encapsulation and OSPF process 1 in area 0 (pp. 7, 18–20). The live settings appear above.

## Switching and ACLs

The report excerpt (p. 19) lists VLANs 10, 20 and 30 on the multilayer switch, Fa0/1 in trunk mode, Fa0/2–4 as VLAN 10 access ports and Fa0/10–12 as VLAN 30 access ports. Verify the switch's actual port map, trunk membership and spanning-tree state in the simulation.

The report excerpt (p. 18) places ACL 101 inbound on campus subinterfaces .10 and .30. It lists TCP destination ports 25 and 110 for 192.168.10.4, TCP 20 and 21 for 192.168.10.3, UDP 53 for 192.168.10.11, a TCP established match, and a deny toward 192.168.10.0/24. The live router output above establishes the applied rule order and placement. The TCP established match checks TCP flags. See [discrepancies](../documentation/Discrepancies.md) for conflicts with the report’s flowchart and observed pings.

## Packet Tracer server settings

| Service | Evidence from report captures |
| --- | --- |
| DHCP (p. 13) | On. Admin, Academics and Labs pools start at .50 in their respective /24s, use .1 as their gateway, and advertise DNS 192.168.10.11. Each shows 206 max users. A separate serverPool starts at 10.10.10.1/24 and advertises gateway 192.168.10.1 and DNS 0.0.0.0. Client lease tests are pending. |
| DNS (p. 13) | On. A records map ftp.campus.com to 192.168.10.3, mail.campus.com to 192.168.10.4 and www.campus.com to 192.168.10.11. |
| HTTP (p. 14) | The client displays the Packet Tracer landing page at www.campus.com. |
| FTP (p. 14) | On. The administrative entry shows RWDNL and the student entry shows RN. Usernames and passwords are omitted. |
| SMTP/POP3 (p. 14) | Both services are on for the lab domain campus.com. Account details are omitted. |

## Read-only checks for the simulation

On each router, record `show ip interface brief`, `show ip route`, `show ip ospf neighbor`, `show ip protocols` and the interface and OSPF sections of `show running-config`. Check ACL 101 with `show access-lists 101` and `show ip interface`. On switches, record `show vlan brief`, `show interfaces trunk` and `show interfaces status`. Inspect each server's IP configuration and Services panels locally. Omit account entries, passwords and secrets from any exports or screenshots.
