# Test results

## Live verification on 29 November 2026

Checked in Packet Tracer 9.0.0. The Desktop copy and uploaded original matched byte for byte.

| Check | Observed result |
| --- | --- |
| Campus OSPF adjacency | Initially 2WAY/DROTHER during startup. Later FULL/DR with router ID 192.168.40.1 at 10.0.0.2 on Gi0/1. |
| Campus route to branch LAN | 192.168.40.0/24 learned through OSPF process 1, intra-area, next hop 10.0.0.2 on Gi0/1, distance 110, metric 2. |
| Campus router to branch gateway | Ping to 192.168.40.1 received 5 of 5 replies. |
| Branch router interfaces | Gi0/0 at 192.168.40.1 and Gi0/1 at 10.0.0.2 were both up/up. |
| Admin1 to Lab3 ICMP | The first Simple PDU failed. The second succeeded. The cause of the first failure was not traced. |
| Lab3 to Admin1 ICMP | The Simple PDU failed, consistent with the applied ACL. |
| DHCP server configuration | The server had static 192.168.10.10/24 with gateway 192.168.10.1. The service panel showed the campus pools and serverPool. Client lease renewal was not tested. |

[Live ICMP result capture](../images/live-icmp-results.png)

## Historical report results

The report captures below are kept as historical evidence. Live client lease renewal, intra-VLAN ping and application transactions remain pending.

| Check | Historical evidence | Result |
| --- | --- | --- |
| OSPF neighbor and branch route | Campus CLI, p. 12 | Neighbor 192.168.40.1 at 10.0.0.2 was FULL/DR on Gi0/1. An OSPF route to 192.168.40.0/24 used 10.0.0.2. |
| Admin-to-Lab ICMP | Admin1 terminal, p. 15 | 4 of 4 replies from 192.168.30.51. |
| Lab-to-Admin ICMP | Lab3 terminal, p. 15 | 0 of 4 replies from target 192.168.10.51. The gateway at 192.168.30.1 returned destination-host-unreachable messages. |
| FTP upload and download | Client terminals, p. 16 | Admin1 uploaded a 30-byte test file. Lab1 downloaded a 30-byte file with the same name. |
| SMTP/POP3 email | Client dialogs, p. 17 | Admin1 reported Send Success. A message from the administrative mailbox appeared in the Lab1 inbox. |
| DNS and HTTP | DNS records, browser and mail client, pp. 13–14, 17 | The browser displayed the lab landing page by name and the mail client reported resolving the mail host to 192.168.10.4. |
| DHCP and intra-VLAN ping | DHCP settings, p. 13, and report matrix, p. 21 | Pool settings are visible. The report claims zero intra-VLAN ping loss. A client lease and the intra-VLAN ping exchange still need direct verification. |

Report captures: [routing and OSPF](../images/ospf-and-routes.png), [Admin-to-Lab ping](../images/admin-to-lab-ping.png), [Lab-to-Admin ping](../images/lab-to-admin-ping.png).

## Rerun procedure

1. Open a working copy in Packet Tracer and let links and routing converge. Record the Packet Tracer version and the copy tested.
2. Capture the route and neighbor tables on both routers. Test from a branch client to a permitted campus destination.
3. Renew a lease on one client in each campus VLAN. Record the address, mask, default gateway and DNS. Ping a same-VLAN peer.
4. Confirm the current Admin and Lab host addresses. Repeat both ICMP directions and record packet counts, gateway responses and ACL counters.
5. Resolve each service hostname and load the lab HTTP page. Use replacement lab credentials and disposable files to test FTP permissions. Send a test message from Admin to Lab and retrieve it from the receiving client.
6. Record the source, destination, observed result and evidence for each test. Retain screenshots only after inspecting them for credentials and registration numbers.
