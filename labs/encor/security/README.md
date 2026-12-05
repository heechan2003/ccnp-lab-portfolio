# Security — device access, ACLs and CoPP

![Topology](topology.png)

Import [`security.unl`](security.unl) to build this topology — nodes and cabling only.

ENCOR 5.1.a/b, 5.2.a/b · 3 IOL L3 routers + 2 VPCS · Oct 2026

## Addressing

| Subnet | Name | Who uses it |
|---|---|---|
| 10.10.10.0/24 | USERS | R1 `.254`, VPC1 `.31` |
| 10.10.30.0/24 | SERVERS | R3 `.254`, VPC2 `.32`, TACACS+ server `.39` (not built) |
| 10.1.2.0/24 | R1–R2 | R1 `.1`, R2 `.2` |
| 10.2.3.0/24 | R2–R3 | R2 `.2`, R3 `.3` |
| 10.0.0.x/32 | Loopback0 | R1 `10.0.0.1` the NOC, R2 `10.0.0.2` the protected core, R3 `10.0.0.3` an untrusted peer |

## Links

| Link | Interfaces | Type |
|---|---|---|
| R1–R2, R2–R3 | Et0/0 → Et0/0, Et0/1 → Et0/0 | routed |
| R1–VPC1, R3–VPC2 | Et0/1, Et0/1 | routed, host LAN |

OSPF area 0 on every interface, so CoPP has a routing protocol to protect.

## Configured

- R2's VTY lines: SSH version 2 only on a 2048-bit RSA key, a local privilege-15 account
  stored as a `secret`, and inbound access-class `VTY-ACCESS` admitting only `10.0.0.1`.
  R1 sources its SSH from Loopback0
- AAA on R2: TACACS+ group `TAC` with a 2-second timeout, `VTY` login and exec
  authorization lists of `group TAC local`, and a `CONSOLE` login list of `local` only.
  No server answers, so every VTY login exercises the fallback
- `USERS-IN` inbound on R1's USERS interface: 10 denies the users the `10.0.0.0/24`
  loopbacks, 20 permits anything else sourced from USERS, and spoofed sources hit the
  implicit deny
- `SERVERS-OUT` outbound on R3's SERVERS interface: only ICMP echo and echo-reply reach
  the servers
- CoPP on R2: class `COPP-ROUTING` matches OSPF and takes no action, class `COPP-ICMP` is
  policed at 8000 bps

## Faults diagnosed

| Symptom | Cause |
|---|---|
| NOC's SSH refused before a password prompt, R2 unchanged | R1's `ip ssh source-interface Loopback0` removed, sessions sourced from `10.1.2.1` |
| NOC's SSH refused, telnet now reaches a login prompt | VTY lines set to `transport input telnet` |
| Nothing broken, but R3 now gets a password prompt | `access-class VTY-ACCESS out` instead of `in` |
| Correct password rejected over SSH, console fine | `VTY` login list cut to `group TAC`, no `local` behind the unreachable server |
| Password accepted, session closes at once | `VTY` exec authorization list cut to `group TAC` |
| NOC lands at `R2>` with a privilege-15 account | `authorization exec VTY` removed from the VTY lines |
| VPC1 reaches its gateway and nothing beyond, routing healthy | `USERS-IN` applied outbound instead of inbound |
| Nothing broken, but users can ping the device loopbacks | loopback deny moved below the sequence-20 permit |
| Users ping the server, the server cannot ping the users | `SERVERS-OUT` sequence 20, echo-reply, removed |
| R2 answers no pings, transit traffic and SSH fine | `COPP-ICMP` policer set to drop conforming traffic too |
| Users–servers traffic stops after about 40 s, OSPF config unchanged | drop-all policer added to `COPP-ROUTING`, R2's control plane discarding OSPF |

## Notes

No TACACS+ or RADIUS server runs here: R2 is built as a client of `10.10.30.39`, which
never answers, so what is graded is the client configuration and the fallback to the
local account.
