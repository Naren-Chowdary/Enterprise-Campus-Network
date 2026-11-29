# Configuration discrepancies

## Resolved from the simulation

- The campus WAN is 10.0.0.0/30 on Gi0/1 and the branch LAN is 192.168.40.0/24. These match the report's routing capture. Branch switch VLAN membership remains unchecked.
- The campus router uses SECURE_ADMIN inbound on Gi0/0.20 and Gi0/0.30. Its final permit allows other IP traffic. The ACL 101 excerpt on p. 18 describes a different policy.
- The Admin subinterface relays to 192.168.10.3, which the report identifies as the FTP host. Academics and Labs relay to 192.168.10.10, the verified address of the DHCP server. Client lease behavior still needs verification.

## Source comparison

| Topic | Conflicting evidence | Live verification |
| --- | --- | --- |
| WAN subnet | Page 8 lists 10.10.10.0/30. Pages 19–20 use 10.1.1.0/30. Page 12 shows 10.0.0.0/30 on campus Gi0/1, local .1, neighbor .2. The DHCP serverPool on p. 13 independently uses 10.10.10.1 with a /24 mask. | Inspect both WAN interfaces and OSPF statements. Check whether serverPool is in use before drawing a connection to the WAN addressing. |
| Branch LAN | Page 8 lists VLAN 40 and 192.168.40.0/24. Page 20 advertises 172.16.1.0/24. Page 12 shows an OSPF route to 192.168.40.0/24. | Inspect the branch LAN interface, access ports and a branch PC. |
| ACL placement and policy | The pp. 7–8 flowchart describes inbound .20, directional ICMP handling and a general permit. Page 18 shows inbound .10/.30, service permits and a deny toward Admin, with no explicit ICMP echo-reply permit or catch-all permit in the printed excerpt. Page 15 shows an Admin-to-Lab ping succeeding and a Lab-to-Admin ping failing. | Capture the full applied ACL and check individual rule counters with both ping directions. |
| FTP permissions | Page 14 gives the student entry RN (read and rename). Page 16 says other PCs can access and rename. Page 20 says read and list, and p. 21 describes read-only access. The page 16 client capture demonstrates a download. | Inspect the permission flags and test list, download, rename and upload on disposable files in a working copy. |
| DHCP pool limits | The three campus pools start at .50 and each lists 206 users. A contiguous range of 206 would reach .255, the broadcast address of a /24. The capture shows the configured count. | Check actual lease behavior and the effective range. |
| Scope of results | The report discusses OSPF convergence, port security and overall service success. The included screenshots cover one adjacency, specific packet tests and individual application transactions. | Record per-test observations, including any convergence timing or port-security checks specifically performed. |
