# Addressing and topology

The [logical topology screenshot](../images/logical-topology.png) and [branch detail](../images/branch-detail.png) come from page 12 of the project report. The branch image is a crop of the same capture.

The [live topology capture](../images/live-topology.png) confirms the same visible layout. The capture shows two Cisco 2911 routers, a campus Catalyst 3560-24PS, three campus Catalyst 2960-24TT access switches, one branch Catalyst 2960-24TT access switch and four centralized Server-PT nodes. Each campus access switch has three PCs. The branch has four.

| Segment | VLAN in report schematic (p. 8) | IPv4 prefix in routing capture (p. 12) | Campus router local address or branch evidence |
| --- | --- | --- | --- |
| Administration | 10 | 192.168.10.0/24 | 192.168.10.1 on Gi0/0.10 |
| Academics | 20 | 192.168.20.0/24 | 192.168.20.1 on Gi0/0.20 |
| Laboratories | 30 | 192.168.30.0/24 | 192.168.30.1 on Gi0/0.30 |
| Branch office | 40 | 192.168.40.0/24 | 192.168.40.1 on branch Gi0/0, verified live. Switch VLAN membership needs verification. |
| WAN | — | 10.0.0.0/30 | Campus Gi0/1 10.0.0.1, OSPF peer 10.0.0.2 |

The campus routing screenshot shows no gateway of last resort. See the [addressing discrepancies](Discrepancies.md) for the other values in the report.
