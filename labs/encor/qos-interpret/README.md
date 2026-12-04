# QoS — Interpreting MQC Policies

![Topology](topology.png)

Import [`qos-interpret.unl`](qos-interpret.unl) to build this topology — nodes and cabling only.

ENCOR 1.4 · 3 IOL L3 routers · Sep 2026

## Addressing

| Subnet | Name | Who uses it |
|---|---|---|
| 10.1.2.0/24 | R1–R2 | R1 `.1`, R2 `.2` |
| 10.2.3.0/24 | R2–R3 | R2 `.2`, R3 `.3` |
| 10.0.0.x/32 | Loopbacks | R1 `10.0.0.1`, R2 `10.0.0.2`, R3 `10.0.0.3` |

Static host routes between the loopbacks, no IGP. R1-to-R3 traffic is transit through R2.

## Links

| Link | Interfaces | Type |
|---|---|---|
| R1–R2 | Et0/0 → Et0/0 | routed, `BRANCH-OUT` outbound on R1, `EDGE-IN` inbound on R2 |
| R2–R3 | Et0/1 → Et0/0 | routed, no QoS |

## Configured

- **Classification on R2** — `VOICE` is match-all on DSCP EF; `SCAVENGER` is match-any on
  AF11 or CS1
- **Edge re-marking** — `EDGE-IN` re-marks `VOICE` to AF31 on ingress, a trust boundary
  written as a router policy
- **Policing** — `SCAVENGER` limited to 8000 bps with a 1500-byte burst, excess dropped.
  Fifty 1400-byte AF11 pings lose 49; the same burst marked EF is untouched
- **Shaping and queueing on R1** — `BRANCH-OUT` gives its own `VOICE` class a 128 kbps
  strict priority queue, and shapes class-default to 256000 bps with fair-queue and WRED

## Faults diagnosed

| Symptom | Cause |
|---|---|
| `VOICE` still names `dscp ef`, policy attached correctly, no EF packet classified | `match precedence 3` added to the match-all class — EF already implies precedence 5 |
| Everything from R1 lands in class-default, `VOICE` never counts | `VOICE` matching AF41 instead of EF |
| Voice classified and re-marked, arrives at R3 in the scavenger class | `VOICE` re-marked to CS1 instead of AF31 |
| Policy on the right interface, class structure healthy, nothing from R1 re-marked | `EDGE-IN` moved from input to output on R2 Et0/0 |
| Voice still matched on R1, sharing the shaped default queue with bulk traffic | `priority 128` removed from `VOICE` in `BRANCH-OUT` |
| Shaper attached outbound at ten times the branch rate | `shape average` set to 2560000 — found by reading, since nothing here queues |

## Notes

On IOL 15.0, classification, marking and policing act and count accurately. Shaping,
priority, fair-queue and WRED configure and read back in full but never form a queue, and
a class given a queueing action stops counting packets. IOL also allows one policy-map
per device, and the IOL L2 image has no `mls qos`, so there is no switch and no
hierarchical policy here.
