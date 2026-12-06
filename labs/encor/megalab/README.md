# Mega Lab — campus, edge and security combined

![Topology](topology.png)

Import [`megalab.unl`](megalab.unl) to build this topology — nodes and cabling only.

ENCOR 3.1.a–c, 3.2.b–c, 3.3.b–c, 5.1.a–b, 5.2.a · 3 IOL L3 routers + 4 IOL L2 switches + 3 VPCS · Dec 2026

## Addressing

| Subnet | Name | Who uses it |
|---|---|---|
| VLAN 10 · 10.10.10.0/24 | USERS | R1 `.1`, R2 `.2`, HSRP VIP `.254`, VPC1 `.31`, VPC3 `.33` |
| VLAN 30 · 10.10.30.0/24 | SERVERS | R1 `.1`, R2 `.2`, VRRP VIP `.254`, VPC2 `.32` |
| 10.1.2.0/24 | R1–R2 core | R1 `.1`, R2 `.2` |
| 10.1.3.0/24 | R1 uplink | R1 `.1`, R3 `.3` |
| 10.2.3.0/24 | R2 uplink | R2 `.2`, R3 `.3`, `10.2.3.32` the server's inside global |
| 10.0.0.x/32 | Loopback0 | R1 `.1`, R2 `.2`, R3 `.3` (the internet) |
| AS 65001 / AS 65002 | enterprise / ISP | R1 and R2 / R3 |

R3 holds no route to `10.10.0.0/16` and no default route — only translated traffic is answered.

## Links

| Link | Interfaces | Type |
|---|---|---|
| R1–DSW1, R2–DSW2 | Et0/0 → Et0/0 | 802.1Q trunk, VLANs 10 and 30, dot1Q subinterfaces |
| DSW1–DSW2 | Et1/0–1 | Po1, LACP (DSW1 active, DSW2 passive), 802.1Q trunk |
| DSW1, DSW2 – ASW1, ASW2 | Et0/1–2 → Et0/0, Et0/1 | static 802.1Q trunk, VLANs 10 and 30 |
| ASW1–VPC1, ASW2–VPC2/VPC3 | Et0/2 · Et0/2, Et0/3 | access, VLAN 10 · VLAN 30, VLAN 10 |
| R1–R2 | Et0/2 → Et0/2 | routed, OSPF area 0 |
| R1–R3, R2–R3 | Et0/1 → Et0/0, Et0/1 → Et0/1 | routed, eBGP, NAT outside |

## Configured

- Rapid PVST+: DSW1 root for VLAN 10, DSW2 for VLAN 30; root guard on the downlinks,
  PortFast and BPDU guard on host ports
- HSRPv2 group 10 with R1 Active at 110, VRRP group 30 with R2 Master at 110; each tracks
  its own BGP default route with a decrement of 20
- OSPF on the core link and loopbacks; eBGP from each edge router to R3, which sends a
  per-neighbor default and no iBGP runs between R1 and R2
- PAT on both edge routers (`NAT-INSIDE`), static NAT on R2: `10.10.30.32` ↔ `10.2.3.32`
- SSH v2, AAA local login and exec authorization; `VTY-ACCESS` admits only the other edge
  router's loopback; `USERS-IN` on both VLAN 10 subinterfaces keeps users off the edge loopbacks

## Faults diagnosed

| Symptom | Cause |
|---|---|
| VPC1 cut off, ASW1's uplinks up and trunking | ASW1 given VLAN 10 priority 4096, root guard blocked it on both DSWs |
| VLAN 10 cannot reach the server, STP inconsistencies on both DSWs | both ends of Po1 LACP passive, members never bundled |
| VPC3 and the server unreachable both ways, gateways fine | VLAN 30 removed from DSW1's trunk to R1 |
| R1–R2 loopback traffic detouring through the ISP | R1's core link OSPF-passive, BGP unable to fill in past AS_PATH loop prevention |
| ISP cannot reach the server, R2's static NAT intact | R1's VRRP priority 120 took Master, replies left through R1 and were overloaded |
| ISP cannot reach the server, R2's ISP link up | R2's neighbor at `remote-as 65003`: BGP default lost, track down, VRRP moved to R1 |
| ISP lost R1's loopback, BGP session Established | network statement replaced with `10.0.0.0/24`, no exact match in the table |
| VLAN 10 stays on R1 after it loses its default route | HSRP track decrement 5, R1 at 105 still above R2's 100 |
| VLAN 10 has no internet, the server does | `ip nat inside` removed from R1's VLAN 10 subinterface |
| R2 refused SSH to R1, ISP reaches the password prompt | `VTY-ACCESS` permitting `10.1.3.3` instead of R2's loopback |
| SSH from R1 lands at `R2>` despite privilege 15 | `authorization exec VTY` removed from R2's VTY lines |
| Users still blocked, policy gone on failover | `USERS-IN` missing from R2's VLAN 10 subinterface |

## Notes

DSW1 and DSW2 run `no ip igmp snooping`: with snooping on, the IOL L2 image drops HSRP
hellos and both routers go Active.
