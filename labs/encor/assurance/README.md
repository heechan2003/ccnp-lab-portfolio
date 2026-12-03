# Assurance — IP SLA, NetFlow, ERSPAN, Syslog and SNMP

![Topology](topology.png)

Import [`assurance.unl`](assurance.unl) to build this topology — nodes and cabling only.

ENCOR 4.1–4.4 · 1 CSR1000v + 1 IOL L3 router + 2 IOL L2 switches + 1 Alpine Linux host · Oct 2026

## Addressing

| Subnet | Name | Who uses it |
|---|---|---|
| 10.10.99.0/24 | MGMTNET | CSR1 `.1`, MGMT `.39` — the collector |
| VLAN 10 · 10.10.10.0/24 | USERS | CSR1 `.1`, R2 `.2` |
| 10.0.0.x/32 | Loopbacks | CSR1 `10.0.0.1`, R2 `10.0.0.2` |

MGMT has no route off its own segment. Syslog, traps, NetFlow export and ERSPAN copies
all arrive one-way.

## Links

| Link | Interfaces | Type |
|---|---|---|
| CSR1–MGMT | Gi1 → eth0 | management bridge |
| CSR1–MGMT | Gi3 → eth1 | unused — the local SPAN destination that never delivered |
| CSR1–SW1, SW2–R2 | Gi2 → Et0/0, Et0/1 → Et0/0 | access, VLAN 10 |
| SW1–SW2 | Et0/1 → Et0/0 | 802.1Q trunk |

## Configured

- **IP SLA** — R2 sends an ICMP echo to `10.10.99.1` every 10 seconds. Track 10 follows
  its reachability and gates R2's default route via CSR1. An untracked host route keeps
  the probe alive while the default route is withdrawn
- R2 also runs UDP jitter to CSR1 port 5000 every 30 seconds, with CSR1 as the IP SLA
  responder
- **Syslog and SNMP** — both routers log to MGMT at informational, with millisecond
  timestamps. CSR1 answers SNMP v2c read-only only for hosts in the standard ACL
  `SNMP-MGMT`, and sends link up and link down traps to MGMT
- **Flexible NetFlow** — record `REC-IPV4` (5-tuple, input interface, byte and packet
  counters), exporter `EXP-MGMT` to MGMT on UDP 2055 as v9, monitor `MON-IPV4` inbound on
  CSR1 Gi2
- **ERSPAN** — session 1 on CSR1: Gi2 in both directions, ERSPAN ID 10, to MGMT

## Faults diagnosed

| Symptom | Cause |
|---|---|
| R2 has no default route, both probes OK and track 10 Up | route re-pointed at track 11, which does not exist |
| Jitter probe failing, ICMP probe to the same router healthy | `ip sla responder` removed from CSR1 |
| No syslog from R2, R2 still pings CSR1, its config unchanged | ACL on CSR1 Gi2 dropping the IP SLA 10 probe — track down, default route withdrawn, syslog left without a path |
| CSR1's link messages stop reaching MGMT, its traps for the same events still arrive | CSR1's syslog trap level lowered to errors |
| No syslog from R2, R2 routing normally, its own buffer filling | R2's syslog host removed |
| SNMP polls from MGMT unanswered, traps and ping fine | `SNMP-MGMT` sequence 10 permitting `.40` instead of MGMT |
| Flow cache full, exporter counting packets sent, nothing at MGMT on 2055 | exporter's transport changed to UDP 9996 |
| NetFlow data records stop after about 30 seconds, traffic still crossing CSR1 | `MON-IPV4` removed from Gi2 — the cache emptied as entries timed out |
| No ERSPAN copies at MGMT, everything else still arriving | ERSPAN session shut down |
| Fewer ERSPAN copies, the 10-second pair now a single packet | source changed from both directions to rx only |

## Notes

Neither IOL image has SPAN of any kind, and CSR1 accepts a local SPAN session but never
sends a copy out of its destination port, Gi3. ERSPAN is the one working mirror; local
SPAN on the switches and RSPAN were written out, not run. MGMT runs no collector
software: each export was confirmed arriving with `tcpdump`.
