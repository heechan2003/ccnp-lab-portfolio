# Virtualization — VRF-lite, GRE and IPsec VTI

![Topology](topology.png)

Import [`virtualization.unl`](virtualization.unl) to build this topology — nodes and cabling only.

ENCOR 2.2.a/b · 3 IOL L3 routers + 2 VPCS · Oct 2026

## Addressing

| Subnet | Name | Who uses it |
|---|---|---|
| 10.10.10.0/24 · VRF RED | site A RED LAN | R1 Et0/1 `.254`, VPC1 `.31` |
| 10.10.10.0/24 · VRF BLUE | site A BLUE LAN | R1 Et0/2 `.254`, VPC2 `.32` |
| 10.10.30.0/24 · VRF RED | site B RED servers | R3 Loopback10 `.254` |
| 10.10.20.0/24 · VRF BLUE | site B BLUE servers | R3 Loopback20 `.254` |
| 10.1.3.0/24 · RED and BLUE | Tunnel10 and Tunnel20 | R1 `.1`, R3 `.3` on both |
| 10.1.2.0/24, 10.2.3.0/24 | underlay links | R1 `.1` – R2 `.2`, R2 `.2` – R3 `.3` |
| 10.0.0.x/32 | Loopback0 | R1, R2, R3 — the tunnel endpoints |

R2 is the provider: global table only, and it never learns a customer route.

## Links

| Link | Interfaces | Type |
|---|---|---|
| R1–R2, R2–R3 | Et0/0 → Et0/0, Et0/1 → Et0/0 | routed underlay, OSPF area 0 |
| R1–VPC1 | Et0/1 | VRF RED |
| R1–VPC2 | Et0/2 | VRF BLUE |

## Configured

- VRFs `RED` and `BLUE` on R1 and R3, multiprotocol definition with an IPv4 address
  family. No customer subnet reaches the global table on any router
- Tunnel10 in RED: GRE between the two Loopback0s, its endpoints resolved in the global
  table
- Tunnel20 in BLUE: an IPsec VTI between the same two loopbacks, protected by profile
  `VTI-PROF`
- IKEv1 phase 1 with AES, SHA, DH group 5 and a pre-shared key; an ESP-AES transform set
  in tunnel mode
- Static routes inside each VRF, across that customer's tunnel

## Faults diagnosed

| Symptom | Cause |
|---|---|
| RED cannot reach site B, BLUE and the provider fine | R1's Tunnel10 shut down |
| RED cannot reach site B, Tunnel10 up/up at both ends | R1's Tunnel10 destination set to R2's loopback, R2 drops the GRE |
| RED cannot reach site B, Tunnel10 up/up, R1 unchanged | R3's Tunnel10 sourced from its physical link, R1 discards GRE not from `10.0.0.3` |
| RED cannot reach site B, the static route present in R1's config | route re-entered without `vrf RED`, unresolved in the global table |
| VPC2 pings its gateway and nothing beyond, RED fine | R1's Et0/2 taken out of VRF BLUE and readdressed in the global table |
| BLUE cannot reach `10.10.20.254`, R3's interfaces all up | R3's Loopback20 moved into VRF RED |
| BLUE cannot reach site B, R3's Tunnel20 down | `tunnel protection ipsec profile VTI-PROF` removed from R3's Tunnel20 |
| IKE phase 1 up, no IPsec SAs | R1's Tunnel20 switched to `tunnel mode gre ip`, phase 2 proxy identities mismatch |
| BLUE down, crypto sessions active, GRE fine, customer configs unchanged | R2 dropping ESP from R1: encaps climbing at R1, decaps flat at R3 |

## Notes

IOL 15.0 runs IKEv1 only and has no DH group 14, so group 5 is used. It silently drops
`esp-sha-hmac` from the transform set, so the SA runs `esp-aes` alone. Transit traffic is
encrypted only with `no ip route-cache cef` on R1's BLUE LAN interface.
