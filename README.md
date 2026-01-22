<div align="center">

# OSPF and EIGRP: Three Branches with a Web Server ACL

![Lab](https://img.shields.io/badge/Lab-Cisco%20Packet%20Tracer-0A66C2)
![Level](https://img.shields.io/badge/Level-CCNA-1f6feb)
![Topic](https://img.shields.io/badge/Topic-OSPF-2ea44f)

</div>

---

## Overview

Branch A runs EIGRP AS 100, branches B and C run OSPF, and the routes are redistributed so that all three can talk. A web server sits behind the central router, with an extended ACL designed to control who can open it.

| Item | Detail |
|---|---|
| **Lab date** | 22 January 2026 |
| **Branch A** | EIGRP 100, VLANs 90 to 120 (192.168.9.0 to 192.168.12.0) |
| **Branch B** | OSPF, VLANs 10 to 40 (192.168.1.0 to 192.168.4.0) |
| **Branch C** | OSPF, VLANs 50 to 80 (192.168.5.0 to 192.168.8.0) |
| **WAN links** | 10.1.1.0/24 and 30.1.1.0/24 |
| **Web server** | Network 200.100.100.0/24 |

## Topology

<p align="center">
  <img src="topology.png" alt="Topology" width="900">
</p>

## Key Configuration

```cisco
! ACL as written in the topology
ip access-list extended web
 permit tcp host 192.168.11.0 host 200.100.100.2 eq 80
 deny tcp any host 200.100.100.2 eq 80
 permit ip any any
```

## Verification

### EIGRP routes on router0

Router0 learns the four networks of Branch A through EIGRP, plus the automatic summaries to Null0.

![EIGRP routes on router0](01-eigrp-routes-on-router0.png)

### OSPF neighbor on router0

Router0 is FULL with the central router over the serial link.

![OSPF neighbor on router0](02-ospf-neighbor-on-router0.png)

### Route table on router1

The central router holds OSPF, external and connected routes.

![Route table on router1](03-route-table-on-router1.png)

### Route table on router1 end

The rest of the table, with the web server network connected on Fa0/0.

![Route table on router1 end](04-route-table-on-router1-end.png)

### OSPF routes on router1

The networks of Branch A arrive as O E2 with cost 20.

![OSPF routes on router1](05-ospf-routes-on-router1.png)

### Ping from branch A to branch C

PC20 reaches 192.168.7.2. The first packet is lost, then 3 replies arrive.

![Ping from branch A to branch C](06-ping-from-branch-a-to-branch-c.png)

### Ping from branch B to branch A

PC4 reaches 192.168.10.2 with 4 of 4 replies.

![Ping from branch B to branch A](07-ping-from-branch-b-to-branch-a.png)

### Ping from branch C to branch A

PC7 reaches 192.168.10.2 with 4 of 4 replies.

![Ping from branch C to branch A](08-ping-from-branch-c-to-branch-a.png)

> 📝 **Note:** The screenshots prove the routing. They do not include a test of the ACL. `host 192.168.11.0` matches only that single address, so to allow the whole VLAN 110 the line should be `permit tcp 192.168.11.0 0.0.0.255 host 200.100.100.2 eq 80`.

## Key Takeaways

- An ACL is read from top to bottom and stops at the first match, so the permit line must come before the deny line.
- `host` matches one address. A whole subnet needs a **wildcard mask** such as 0.0.0.255.
- The last line, `permit ip any any`, is needed because every ACL ends with a hidden deny.

## Files

| File | Description |
|---|---|
| `OSPF-EIGRP-Three-Branches-with-a-Web-Server-ACL.pkt` | Packet Tracer lab file |
| `topology.png` | Network diagram |
| `01-eigrp-routes-on-router0.png` to `08-ping-from-branch-c-to-branch-a.png` | Verification screenshots |

*Lab completed on 22 January 2026. Uploaded to GitHub in December 2026.*

---

<div align="center">

**Maaz Khan** · CCNA-Certified Network & NOC Engineer

[Portfolio](https://maazkhan7.github.io) · [More labs](https://github.com/Maazkhan7?tab=repositories)

</div>
