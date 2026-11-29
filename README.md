# Enterprise Campus Network

A Cisco Packet Tracer lab that connects three campus departments and a remote branch. The campus router provides a gateway for each department, exchanges routes with the branch over OSPF, and applies an ICMP policy to traffic entering from Academics and Laboratories. Four campus servers host shared network and application services.

[Topology](#topology) · [Addressing](#ipv4-addressing) · [Traffic policy](#traffic-policy) · [Live results](#live-verification) · [Lab walkthrough](#lab-walkthrough)

## Topology

![Packet Tracer topology showing the main campus, VLAN access switches, four campus servers, and a remote branch](images/live-topology.png)

| Site | Devices | Role |
| --- | --- | --- |
| Main campus | Cisco 2911 router, Catalyst 3560-24PS, three Catalyst 2960-24TT switches | Departmental access, 802.1Q aggregation, inter-VLAN routing, and WAN routing |
| Server farm | Four Server-PT nodes | DHCP, DNS and HTTP, SMTP/POP3, and FTP |
| Remote branch | Cisco 2911 router, Catalyst 2960-24TT, four PCs | Branch LAN access and OSPF connectivity to campus |

The main campus router uses one physical link with three 802.1Q subinterfaces for the campus VLANs. A separate routed link connects the two 2911 routers. [Branch detail](images/branch-detail.png)

## IPv4 addressing

| Segment | VLAN | Subnet | Gateway or link endpoints |
| --- | --- | --- | --- |
| Administration | 10 | `192.168.10.0/24` | `192.168.10.1` on campus Gi0/0.10 |
| Academics | 20 | `192.168.20.0/24` | `192.168.20.1` on campus Gi0/0.20 |
| Laboratories | 30 | `192.168.30.0/24` | `192.168.30.1` on campus Gi0/0.30 |
| Branch office | Switch VLAN unverified | `192.168.40.0/24` | `192.168.40.1` on branch Gi0/0 |
| Campus-to-branch WAN | Routed link | `10.0.0.0/30` | Campus `10.0.0.1`, branch `10.0.0.2` |

Both routers use OSPF process 1 in area 0. The campus router learns the branch LAN through `10.0.0.2`. [Addressing and topology notes](documentation/Addressing.md)

## Traffic policy

The campus router applies the extended ACL `SECURE_ADMIN` inbound on the Academics and Laboratories subinterfaces. It permits ICMP echo replies headed to Administration, denies new ICMP echo requests from either of those subnets to Administration, and permits remaining IP traffic. This lets an Admin host initiate a ping to a Lab host and receive its reply. The filter is specific to the configured ICMP traffic.

The academic report also describes a policy based on ACL 101. The live router configuration establishes the policy applied in the saved simulation. [Configuration evidence](configurations/README.md) · [Report discrepancies](documentation/Discrepancies.md)

## Shared services

| Service | Address | Review evidence |
| --- | --- | --- |
| DHCP | `192.168.10.10` | Server address and pool settings inspected live. Client lease renewal is pending. |
| DNS and HTTP | `192.168.10.11` | The report shows the DNS records and the lab page opening by hostname. |
| FTP | `192.168.10.3` | The report shows an Admin upload and a Lab download. The documented permission flags differ across report sections. |
| SMTP and POP3 | `192.168.10.4` | The report shows a successful send and receipt in the Lab inbox. |

The Administration subinterface relays DHCP to `192.168.10.3`. Academics and Laboratories relay to the verified DHCP server at `192.168.10.10`. This is an open item for client-side testing. [Service details](configurations/README.md#packet-tracer-server-settings)

## Live verification

| Check | Result in Packet Tracer 9.0.0 |
| --- | --- |
| OSPF adjacency | Reached `FULL/DR` after startup |
| Campus route to branch | Learned `192.168.40.0/24` through OSPF via `10.0.0.2` |
| Campus router to branch gateway | 5 of 5 ICMP replies |
| Admin1 to Lab3 | First Simple PDU failed. The repeat succeeded. |
| Lab3 to Admin1 | Simple PDU failed, consistent with the applied ACL |

See the full log for the live ICMP capture, the report’s historical results, and checks still pending. [Test results and rerun procedure](documentation/Test-Results.md)

## Lab walkthrough

If you have an authorized copy of the Packet Tracer project, open a working copy in Packet Tracer 9.0.0 and let the links and routing converge. [Simulation availability](simulation/README.md)

1. On the campus router, run `show ip ospf neighbor` and `show ip route 192.168.40.0` to check the adjacency and learned route.
2. Ping `192.168.40.1` from the campus router to check branch gateway reachability.
3. Send a Simple PDU from Admin1 to Lab3, then send one in the reverse direction. Compare the outcomes with `show access-lists SECURE_ADMIN`.
4. Use the test log to check DHCP leases, DNS resolution, HTTP, FTP permissions, and email on a working copy.
