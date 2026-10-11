# Multicast — PIM Sparse Mode and RPF

![Topology](topology.png)

Import [`multicast.unl`](multicast.unl) to build this topology — nodes and cabling only.

ENCOR 3.3.d · 5 IOL L3 routers · Sep 2026

## Addressing

| Subnet | Name | Who uses it |
|---|---|---|
| 10.1.2.0/24 | R1–R2 | R1 `.1`, R2 `.2` |
| 10.1.3.0/24 | R1–R3 | R1 `.1`, R3 `.3` |
| 10.2.3.0/24 | R2–R3 | R2 `.2`, R3 `.3` |
| 10.2.4.0/24 | R2–R4 | R2 `.2`, R4 `.4` |
| 10.3.5.0/24 | R3–R5 | R3 `.3`, R5 `.5` |
| 10.10.10.0/24 | Source LAN | R1 `.254`, the multicast source |
| 10.10.30.0/24 | Receiver LAN | R5 `.254`, the group member |
| 10.0.0.x/32 | Loopbacks | R2's `10.0.0.2` is the RP |

Group `239.1.1.1` throughout. The OSPF underlay is carried over from the IGP lab.

## Links

| Link | Interfaces | Type |
|---|---|---|
| R1–R2, R2–R3 | Et0/0 → Et0/0, Et0/1 → Et0/1 | routed, PIM-SM |
| R1–R3 | Et0/1 → Et0/0 | routed, PIM-SM, OSPF cost 100 |
| R3–R5 | Et0/2 → Et0/0 | routed, PIM-SM |
| R2–R4 | Et0/2 → Et0/0 | routed, OSPF only — R4 runs no PIM |
| R1 LAN, R5 LAN | Et0/2, Et0/1 | source and receiver LANs, no host attached |

## Configured

- Multicast routing and PIM sparse-mode on R1, R2, R3 and R5, on every interface from
  source LAN to receiver LAN, loopbacks included
- Static RP `10.0.0.2` on all four PIM routers
- R5's receiver LAN interface joins `239.1.1.1` itself — VPCS cannot send IGMP reports
- R3's RPF interface for the source is toward R2, not the direct link to R1
- A ping to the group from R1's source LAN is answered by `10.10.30.254`: shared tree
  through the RP first, then an (S,G) source tree on R5

## Faults diagnosed

| Symptom | Cause |
|---|---|
| Group stops arriving, OSPF on the same link stays up | PIM removed from R3's RPF interface toward R2 |
| All multicast stops everywhere, unicast untouched | `ip multicast-routing` removed on the RP |
| Receiver LAN never gets the group, every PIM neighbour up | R5 pointed at a non-existent RP, `10.0.0.9` |
| Receiver joined, source sending, nothing arrives | R3 configured as its own RP, the rest still on R2 |
| R3 missing a PIM neighbour, group still delivered | PIM neighbor-filter on R3 dropping R2's hellos — RPF checks the interface, not the neighbour |
| No router holds state for the group, PIM and RP mapping correct | IGMP join removed from R5's receiver LAN |
